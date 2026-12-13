# State and Deployment Model {#state-deployment-model}

## State ownership

A State is an independent OS installation context within a Sysroot. It owns
its Deployment collection and exactly one persistent `var/` directory.

The following rules are agreed:

1. Deployments in the same State share that State's `var/`.
2. Different States never share `var/`.
3. `var/` is not duplicated per Deployment.
4. A State may exist without Deployments.
5. Removing a State removes its Deployments and State-owned data only after
   protection and transaction checks.
6. A State uses the Ostrya repository associated with the managed
   installation; it does not own an independent repository in the current
   model.

State identifiers, metadata, and exact directory names remain unresolved.

## Deployment identity

A Deployment is an independently identified administrative object. It
references exactly one Ostrya Commit, but its identity is not the Commit
checksum. Multiple Deployments may reference the same Commit.

The Deployment ID must be unique within the Sysroot. Its generation
algorithm, uniqueness scope, and directory naming scheme remain open.

## deploy.toml

Every Deployment has a file named `deploy.toml`. Its eventual schema must
include, at minimum:

- Schema version.
- Deployment ID and owning State ID.
- Ostrya Commit reference/checksum.
- OS identity derived from committed OS metadata such as `/etc/os-release`.
- Kernel information and boot-artifact associations.
- Creation/provenance data required for lifecycle management.

Field names, types, canonical serialization, integrity protection, and
forward-compatibility rules require a separate schema specification.

The file must not persist a mutable booted/not-booted flag. Booted identity
is runtime state and must be detected independently.

## Per-Deployment /etc

Each Deployment owns an `etc/` directory used as the OverlayFS upper
directory. The lower directory is `/usr/etc` from the selected Composefs
image. The runtime work directory is created at `/run/etc-work`.

When a new Deployment is created, its initial `etc/` upper state is copied
from a source Deployment. This is a project decision and replaces the
traditional OSTree three-way `/etc` merge model. The copy occurs during
Deployment creation/preparation, not during boot.

The source-selection rule, copy algorithm, atomic publication, and
no-source behavior remain unresolved. A correct implementation must preserve
the semantics required by OverlayFS, including ownership, permissions,
xattrs, ACLs, security labels, whiteouts, and opaque-directory metadata.
A naive recursive copy must not be assumed correct.

## State-level /var

The State's `var/` is persistent and shared by all Deployments in that
State. The exact mapping of `/home`, `/root`, `/opt`, and traditional
`/var` subdirectories must be defined consistently with the chosen Linux
filesystem hierarchy and OS image policy.

## Creation and preparation

Deployment creation is supported both online and offline. Conceptually it
validates the Sysroot, State, Commit, and Composefs image; allocates a unique
ID and staging location; writes `deploy.toml`; initializes the `etc/`
upper state; associates required Kernel and Initramfs artifacts; and
publishes the Deployment only when its required resources are complete.

This sequence is a design outline, not a finalized transaction algorithm.

**Preparation does not activate the Deployment.** Selection for the next
boot is a separate explicit operation.

## Activation, upgrade, and rollback

Activation changes the Deployment intended for a subsequent boot through
the supported boot-entry selection integration. It does not replace the
currently running root. Switching Deployments requires a reboot and
selection of the desired boot entry.

Upgrade is an Ostrya-admin workflow that obtains or resolves a new Commit
using Ostrya's repository APIs and prepares a Deployment from it. Repository
transfer and object-store behavior remain Ostrya responsibilities.

Rollback selects a previously retained Deployment for a subsequent boot.
Ostrya-bootup does not need a special rollback code path: it assembles the
Deployment selected by the boot chain. Rollback policy and retention belong
to Ostrya-admin.

These behaviors are informed by
[OSTree deployment documentation](https://github.com/ostreedev/ostree/blob/main/docs/deployment.md),
[ostree-admin-deploy](https://ostreedev.github.io/ostree/man/ostree-admin-deploy.html),
and [ostree-admin-upgrade](https://ostreedev.github.io/ostree/man/ostree-admin-upgrade.html).

## Removal and protection

A Deployment cannot be removed while it is the booted Deployment, is
selected for the next boot (unless safely replaced in the same transaction),
is pinned or retained, or is referenced by an in-progress operation.

Removal coordinates its metadata, `etc/` upper, BLS entry, and artifact
references. Shared Commits, Composefs objects, UKIs, and PE Addons must
remain while any protected Deployment needs them.

## libostree comparison

| Concern | libostree reference | Ostrya design |
| ------- | ------------------ | ------------- |
| Grouping | Stateroot | State |
| Shared persistent data | One `/var` per stateroot | One `var/` per State |
| Deployment identity | Commit plus deployment serial in common layouts | Independent Deployment ID |
| Immutable content | OSTree commit/tree | Ostrya Commit and Composefs image |
| Configuration | Three-way `/etc` merge | Per-Deployment upper copied at creation |
| Activation | Prepared for later boot | Explicit preparation then activation |
| Rollback | Select retained deployment | Select retained Deployment for reboot |
| Root assembly | OSTree deployment model | Composefs-native Ostrya-bootup |

This is a behavioral comparison, not on-disk or API compatibility.

## Open items

- State and Deployment IDs, paths, and metadata.
- `deploy.toml` schema.
- Source Deployment selection and safe `etc/` copy.
- Persistent-data path mapping.
- Pinning, retention, and rollback policy.
- Whether preparation may be staged/incomplete or must be atomic.
