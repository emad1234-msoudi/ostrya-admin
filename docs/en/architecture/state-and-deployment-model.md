# State and Deployment Model {#state-deployment-model}

## State

A State is an independent operating-system installation context within a
Sysroot. It is conceptually comparable to an OSTree stateroot, but the Ostrya
layout and semantics are project-defined.

A State:

- has its own identity and metadata;
- contains zero or more Deployments;
- owns exactly one persistent `var/` area shared by its Deployments;
- owns exactly one persistent `etc/` upper shared by its Deployments;
- owns one `.etc-work/` directory for the active `/etc` overlay;
- owns a `deployments.toml` registry for Deployment membership and durable boot
  outcomes;
- does not share its `var/` or `etc/` with another State;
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

The State's `deployments.toml` records Deployment membership and durable boot
outcome. It does not identify the currently running Deployment. Current Booted
identity is runtime state under `/run/ostrya/` and must not be stored as a
mutable `booted = true` claim.

## State-scoped /etc

Each State owns exactly one persistent `etc/` upper directory shared by all
Deployments in that State. The lower configuration source is `/usr/etc` from the
selected Deployment's Composefs image. At boot, Ostrya-bootup assembles the
merged `/etc` view using OverlayFS:

- **lowerdir** — `/usr/etc` from the selected Deployment's image;
- **upperdir** — the owning State's persistent `etc/`;
- **workdir** — the owning State's `.etc-work/`.

Deployment creation does not create, copy, or fork an `etc/` upper. The former
source-Deployment copy workflow is superseded. No three-way merge is performed.

A Deployment switch changes the immutable Root and may change the image-provided
`/usr/etc` lower layer, but the State upper remains unchanged. Rollback restores
Root/Commit only; it does not roll back the State's `/etc` configuration or
`/var` data.

The upper and work directories must reside on the same filesystem. The workdir
is internal OverlayFS state, not user configuration data, and cannot be shared
by concurrent overlay mounts.

## State-level persistent data

The State's `var/` and `etc/` are persistent and shared by its Deployments.
Neither is per-Deployment or shared between States. The State's `etc/` is the
upper layer of the active OverlayFS `/etc` view; the selected image provides
`/usr/etc` as lower, and the State's `.etc-work/` is the workdir. The upper and
work directories must reside on the same filesystem.

The supported profile maps `/home` → `/var/home`, `/root` → `/var/roothome`,
`/opt` → `/var/opt`, `/srv` → `/var/srv`, `/usr/local` → `/var/usrlocal`, and
`/mnt` → `/var/mnt`. `/tmp` → `/sysroot/tmp` is transient and outside State
`var/`. The Commit's `/var` directory is empty; target directories are created
in the State's `var/` during boot. `/var/home` is a real State-local directory,
not a symlink to global `/sysroot/home`.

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

Removing a Deployment must coordinate its metadata, State registry association,
BLS entry, and references to shared boot artifacts and repository content. It
must not remove the State's `etc/`, `var/`, or `.etc-work/`. A shared Commit,
Composefs image, UKI, or PE Addon must remain available while any protected
Deployment requires it.

## Relationship to libostree

The State/Deployment concepts are informed by libostree's stateroot and
deployment model. Ostrya's deliberate differences include independent Deployment
IDs, multiple Deployments per Commit, a Composefs-based runtime root,
State-scoped `var/`, and State-scoped `etc/` upper shared across Deployments
time.

See [the libostree reference](../references/libostree.md) for the evidence and
feature-mapping policy.
