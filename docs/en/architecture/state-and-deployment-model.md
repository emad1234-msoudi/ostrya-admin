# State and Deployment Model {#state-deployment-model}

## State

A State is an independent operating-system installation context within a
Sysroot. It is conceptually comparable to an OSTree stateroot, but the Ostrya
layout and semantics are project-defined.

A State:

- has its own identity and metadata;
- contains zero or more Deployments;
- owns exactly one persistent `var/` area;
- shares that `var/` among all Deployments belonging to the State;
- does not share its `var/` with another State;
- may exist before any Deployment is created.

Removing a State is a destructive operation over its Deployments and State-owned
persistent data. It must be guarded by the same booted, retention, reference,
and transaction safety rules as Deployment removal. The exact deletion protocol
is specified separately.

The source/repository binding of a State and cross-storage transfer requirements
remain to be specified. The current design associates State content with the
installation's Ostrya repository; it does not yet define a portable State
migration protocol.

## Deployment identity

A Deployment is an independently identified managed instance that belongs to one
State and references one Ostrya Commit.

Multiple Deployments may refer to the same Commit. A Commit checksum is
therefore not a unique Deployment identifier.

Each Deployment has a `deploy.toml` metadata file. Its required conceptual
content includes a unique Deployment ID, the referenced Commit checksum or
repository reference, the owning State identity, operating-system identity
information derived from the Commit (including relevant `os-release` data),
kernel-related information needed by the management and boot-artifact model,
schema/version information, and other fields justified by the final metadata
specification.

The final identifier encoding, path naming, metadata schema, integrity
protection, and compatibility rules are not defined in this document.

The metadata must not store a mutable claim that the Deployment is currently
booted. Booted identity is runtime state and must be established through the
boot/runtime contract.

## Deployment-specific /etc

Each Deployment owns an independent `etc/` upper directory. The lower
configuration source is `/usr/etc` from the Deployment's Composefs image. At
boot, Ostrya-bootup assembles the merged `/etc` view using OverlayFS.

When Ostrya-admin creates a new Deployment, it copies the `etc/` upper state
from the selected source Deployment. This is a project decision: the
architecture does not adopt OSTree's three-way `/etc` merge workflow.

The copy occurs during Deployment creation/preparation, not during boot. The
copy operation must preserve the semantics of OverlayFS upper data, including
whiteouts, opaque directories, ownership, permissions, extended attributes,
ACLs, and relevant security labels. A plain recursive file copy must not be
assumed sufficient. Atomic publication, interruption recovery, and source
selection must be specified before implementation.

The OverlayFS work directory is the State-level `.etc-work/` directory in
Physical Storage. It is shared by Deployments of that State only for the active
`/etc` overlay mount, and must be on the same filesystem as the selected
Deployment's `etc/` upper. It is not user configuration data. Its lifecycle,
concurrency protection, and stale-work recovery are specified in the
Ostrya-bootup documents.

## State-level persistent data

The State's `var/` is persistent and shared by its Deployments. It is not
per-Deployment and is not shared between States.

The intended model places persistent user and system data in the State-owned
persistent area. The exact mapping of `/home`, `/root`, `/opt`, and traditional
`/var` subdirectories must be reconciled with the applicable Linux filesystem
hierarchy, the OS image's directory policy, and the required mount layout. No
path mapping should be inferred solely from the word "var".

## Creation and activation

Deployment creation and preparation are administrative operations owned by
Ostrya-admin. A Deployment may be created and made ready without being selected
for the next boot.

Next-boot activation is a separate explicit operation. It must update the
project's boot-entry integration according to the agreed boot-selection
contract. Merely creating a BLS entry must not be described as selecting that
entry as the persistent default unless the selected bootloader's documented
interface establishes that behavior.

Switching to another Deployment requires reboot. The running root is not
replaced in place.

## Upgrade and rollback

Upgrade is an Ostrya-admin workflow that uses Ostrya's repository APIs to
resolve or obtain the target Commit and then prepares a Deployment that
references it. Repository transfer, object storage, and repository verification
primitives remain Ostrya responsibilities.

Rollback selects a previously retained Deployment for a subsequent boot.
Ostrya-bootup follows the selected Deployment identity and assembles its root;
it does not need a separate "rollback boot" path.

Retention, pinning, deployment ordering, and rollback policy must be specified
by Ostrya-admin architecture and GC contracts.

## Removal and protection

A Deployment must not be removed while it is the Deployment backing the
currently running system, selected for the next boot (unless a safe replacement
is committed as part of the same defined transaction), explicitly pinned or
retained by policy, referenced by an in-progress administrative or boot
operation, or required by a recovery/fallback contract.

Removing a Deployment must coordinate its metadata, private `etc/` upper, BLS
entry, and references to shared boot artifacts and repository content. A shared
Commit, Composefs image, UKI, or PE Addon must remain available while any
protected Deployment requires it.

## Relationship to libostree

The State/Deployment concepts are informed by libostree's stateroot and
deployment model. Ostrya's deliberate differences include independent Deployment
IDs, multiple Deployments per Commit, a Composefs-based runtime root,
State-scoped `var/`, and per-Deployment `etc/` upper data copied at creation
time.

See [the libostree reference](../references/libostree.md) for the evidence and
feature-mapping policy.
