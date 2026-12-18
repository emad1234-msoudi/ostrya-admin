# Physical Storage and Boot Storage Layout {#storage-layout-specification}

## Status and scope

**Status: Draft specification with owner-confirmed architectural constraints.**
This document is the canonical contract for Physical Storage, mandatory
XBOOTLDR, shared-disk ownership, boot metadata, offline staging, and boot
publication. Exact TOML schemas, identifier grammar, artifact identity grammar,
and filesystem crash-durability details remain implementation-level
specification work.

## 1. Physical Storage

Each Sysroot has its own Physical Storage filesystem:

~~~text
Physical Storage/
├── boot/                         # required XBOOTLDR mount point
├── state/
│   └── <state-id>/
│       ├── var/
│       ├── etc/                     # State-scoped OverlayFS upper
│       ├── .etc-work/
│       ├── deployments.toml         # State Deployment registry/outcomes
│       └── deployments/
│           └── <deployment-id>/
│               └── deploy.toml
├── tmp/                          # transient backing for /tmp; not State data
└── ostrya/
    ├── repo/                     # Ostrya-owned repository
    └── boot-staging/             # Admin-owned staging/cache/transactions
~~~

The Physical Storage `boot/` directory is a real directory and MUST exist for
every valid Sysroot. It is the mount point for the assigned XBOOTLDR. When the
filesystem is unmounted, the underlying directory is not a boot store and MUST
NOT receive published boot resources.

The main Ostrya repository remains at `ostrya/repo/`. Ostrya owns its internal
object layout and repository transactions. XBOOTLDR is not the primary
repository.

Each State owns exactly one independent `var/` area and one persistent `etc/`
OverlayFS upper, both shared by its Deployments. Each State also owns one
`.etc-work/` directory for the active OverlayFS workdir and one
`deployments.toml` registry. A Deployment owns its `deploy.toml` metadata but
does not own an `etc/` upper. The State's `etc/` upper and `.etc-work/` must
reside on the same filesystem.

### State var and FHS path mapping

The supported Ostrya OS profile uses the following persistent-path mapping. The
Commit contains the root-level symlinks shown below and an empty `/var`
directory. The State's `var/` supplies the persistent targets after it is
attached at `/var`.

| Root path    | Commit entry               | State-owned target                                         | Meaning                                                                        |
| ------------ | -------------------------- | ---------------------------------------------------------- | ------------------------------------------------------------------------------ |
| `/var`       | Empty directory            | State `var/` mounted at `/var`                             | Persistent data shared by Deployments in the State.                            |
| `/home`      | Symlink to `/var/home`     | Real directory `var/home/`                                 | User home directories; State-scoped, not redirected to global `/sysroot/home`. |
| `/root`      | Symlink to `/var/roothome` | Real directory `var/roothome/`                             | Root user's home.                                                              |
| `/opt`       | Symlink to `/var/opt`      | Real directory `var/opt/`                                  | Persistent optional software data.                                             |
| `/srv`       | Symlink to `/var/srv`      | Real directory `var/srv/`                                  | Persistent service data.                                                       |
| `/usr/local` | Symlink to `/var/usrlocal` | Real directory `var/usrlocal/`                             | Locally installed software and data.                                           |
| `/mnt`       | Symlink to `/var/mnt`      | Real directory `var/mnt/`                                  | Persistent mount-point data where used.                                        |
| `/tmp`       | Symlink to `/sysroot/tmp`  | Transient Physical-Storage-side path, outside State `var/` | Temporary data; not part of the State's persistent user-data set.              |

The target directories under State `var/` are created during boot by the OS
image's first-boot directory-population mechanism (for example, systemd tmpfiles
where available). They are not seeded from Commit `/var`; Ostrya does not depend
on libostree's optional initial-`/var` content-copy behavior.

`/var/home` MUST be a real directory in the State's `var/`, not a symlink to
`/sysroot/home`. This deliberately avoids OSTree's optional double-indirection
arrangement and ensures user home data belongs to the State. The `/tmp` mapping
is the explicit transient exception and is not stored in State `var/`.

## 2. Sysroot identity and locators

Each Sysroot has both:
- a human-readable **Sysroot ID** for display and administration;
- a stable **Sysroot UUID** for logical identity and its XBOOTLDR namespace.

The Sysroot UUID is not the Physical Storage filesystem UUID, GPT PARTUUID,
State ID, Deployment ID, or Commit checksum. It remains stable for the lifetime
of the Sysroot.

The Physical Storage filesystem UUID and GPT PARTUUID identify storage
locations. If Btrfs subvolumes are used, the subvolume locator is recorded as
additional location information; it does not replace Sysroot UUID.

Sysroot UUID lifecycle is an accepted project rule: an independent clone is a
new logical Sysroot and receives a new UUID; restoring a snapshot of the same
logical Sysroot preserves its existing UUID. A restore that is intentionally
converted into an independent clone must follow the clone rule and regenerate
the UUID.

## 3. Mandatory XBOOTLDR and shared-disk policy

Ostrya is UEFI-only and requires XBOOTLDR for every supported installation. On
GPT, XBOOTLDR has type GUID `bc13c2ff-59e6-4262-a352-b275fd6f7172`; the ESP has
type GUID `c12a7328-f81f-11d2-ba4b-00a0c93ec93b`.

UAPI.1 makes XBOOTLDR optional in the general standard, requires it to be on the
same disk as the ESP when used, permits only one partition of each type per
disk, and states that ESP/XBOOTLDR are shared by all OS installations on that
disk. Ostrya adopts that shared-per-disk model but strengthens it by requiring
XBOOTLDR.

Therefore:
- two Ostrya installations on one disk share that disk's ESP and XBOOTLDR;
- each installation retains independent Physical Storage, State data, and Ostrya
  repository;
- an installation MUST NOT create or claim a private XBOOTLDR on a disk that
  already has the disk's shared XBOOTLDR;
- a separate disk has its own ESP/XBOOTLDR pair when it is independently
  bootable;
- multi-disk bootable roots maintain a set of required BootStores and publish
  consistent boot resources to every store required for boot.

The initial XBOOTLDR compatibility profile is VFAT. Where firmware reads the
filesystems directly, UAPI requires firmware-readable filesystems and the same
filesystem type for ESP and XBOOTLDR. The project must validate this profile
against the actual Boot Manager.

Because Ostrya requires XBOOTLDR, UAPI `$BOOT` always resolves to XBOOTLDR for
supported installations. ESP is separately mounted at `/efi`; XBOOTLDR is
mounted at `/boot`.

## 4. XBOOTLDR layout and ownership

The shared XBOOTLDR contains one standard BLS directory and a separate namespace
for each Sysroot:

~~~text
$BOOT/
├── loader/
│   └── entries/
│       ├── ostrya-<sysroot-uuid-A>-<deployment-id>.conf
│       ├── ostrya-<sysroot-uuid-B>-<deployment-id>.conf
│       └── ...
└── ostrya/
    ├── <sysroot-uuid-A>/
    │   ├── deployment.toml
    │   └── artifacts/
    │       ├── kernels/
    │       └── initrds/
    ├── <sysroot-uuid-B>/
    │   ├── deployment.toml
    │   └── artifacts/
    │       ├── kernels/
    │       └── initrds/
    └── ...
~~~

The standard `loader/entries/` path is shared and MUST remain at the root of
XBOOTLDR as required by UAPI.1. Ostrya entry filenames include Sysroot UUID and
Deployment ID and must be unique under case-insensitive comparison. They must
use the UAPI filename character set and length constraints.

Each `ostrya/<sysroot-uuid>/` namespace is owned by exactly one Sysroot. Its
`deployment.toml` is that Sysroot's authoritative boot inventory. Durable
Deployment outcomes are stored in the owning State's `deployments.toml`;
`artifacts/` contains the Kernel and Initramfs files referenced by its entries.

Initial policy forbids artifact sharing across Sysroot UUID namespaces.
Deployments within one Sysroot may share an artifact only when artifact byte
identity, architecture, compatibility evidence, and the applicable integrity
policy permit it. The main Ostrya repository is never moved into XBOOTLDR.

## 5. deployment.toml: per-Sysroot boot inventory

This file is distinct from each Deployment's `deploy.toml` on Physical Storage.

The per-Sysroot XBOOTLDR `deployment.toml` records the relationship between
Deployment IDs and boot resources. It is the primary reference source for
Ostrya-admin boot-artifact GC. At minimum, its future schema must represent:
- Sysroot UUID and inventory schema version;
- Deployment ID and owning State ID;
- referenced Commit identity;
- the exact BLS entry filename associated with the Deployment;
- exact Kernel and Initramfs artifact IDs and paths;
- architecture, kernel/build identity, compatibility evidence, content digests,
  and applicable integrity-policy metadata;
- publication/transaction generation or equivalent consistency information.

The file is not a copy of the BLS directory and is not a mutable runtime status
file. It MUST NOT contain an authoritative `booted = true` field. Current Booted
identity is runtime evidence under `/run/ostrya/`; durable per-Deployment boot
outcome is recorded in the owning State's `deployments.toml`.

GC loads and validates this inventory first. It then verifies that each listed
BLS entry exists and agrees with the inventory. It does not scan BLS entries to
discover the authoritative Deployment set. Unknown or unlisted BLS entries are
not assumed to be garbage and MUST be preserved for explicit reconciliation.

Exact TOML key names, types, schema versioning, unknown-key policy, integrity
protection, and migration behavior remain TBD.

## 6. Durable Deployment outcomes and current runtime identity

Each State's `deployments.toml` records Deployment membership and durable boot
outcome. Its conceptual outcome distinguishes:

- **Prepared:** the Deployment is complete and available but has not yet
  completed a successful boot.
- **Booted successfully:** the Deployment has crossed the Bootup success
  boundary at least once. This is historical information.
- **Incomplete:** the most recent identifiable boot attempt did not reach the
  Bootup success boundary.

The State registry's durable outcomes are an accepted architectural requirement,
but the exact schema, reader/validation semantics, writer, and Admin/Bootup
handoff are not yet specified.
This document therefore does not assign registry updates to Bootup or Admin. An
attempt that fails before State discovery cannot update a State registry and
remains a boot diagnostic; the treatment of later failures is part of OQ-035.

Current Booted identity is published under `/run/ostrya/` only after successful
root transition. It is the authoritative runtime fact used to protect the
running Deployment. The State registry must not contain a mutable
`booted = true` claim. The registry's historical successful-boot outcome is not
proof that the Deployment is running now.

The State registry is distinct from the per-Sysroot XBOOTLDR `deployment.toml`
boot inventory. The State registry records Deployment membership and boot
outcomes; the XBOOTLDR inventory maps Deployments to BLS entries and
boot-artifact references for publication and GC.

## 7. Attached and detached BootStore operation

The Physical Storage `boot/` mount point exists in both modes.

**Attached mode:** the expected XBOOTLDR is mounted at Physical Storage `boot/`
and its identity is validated. Admin may publish boot resources to it.

**Detached/offline mode:** XBOOTLDR is not mounted. Admin may create and prepare
the Deployment and build/cache Kernel and initramfs files under Physical Storage
`ostrya/boot-staging/`. It MUST NOT write to the unmounted `boot/` directory.
The Deployment is prepared but not boot-published and cannot be selected for
boot.

When XBOOTLDR becomes available, Admin validates its GPT type, PARTUUID,
filesystem identity, disk relationship to ESP, and expected Sysroot namespace;
then it copies and verifies staged resources and performs the publication
transaction. An installer able to mount XBOOTLDR should use attached mode rather
than staging unnecessarily.

## 8. Boot publication transaction

The transaction journal and offline cache live on Physical Storage so that
preparation and recovery remain possible while XBOOTLDR is detached. XBOOTLDR
holds the published inventory and success record.

For each required BootStore, publication proceeds in this order:

1. Acquire the short-lived BootStore coordination lock, then the Sysroot lock.
2. Validate the mounted XBOOTLDR identity and the Sysroot namespace.
3. Build or reuse conventional kernel/initramfs files in Physical Storage
   staging; validate regular-file type, safe paths, supported formats,
   architecture, compatibility evidence, and content digests. Cryptographic
   authentication is governed by the separate security contract.
4. Copy artifacts to unique temporary files on the target XBOOTLDR.
5. Flush and read back/verify the copied bytes according to the tested
   filesystem durability protocol.
6. Publish final artifact names.
7. Publish the updated per-Sysroot `deployment.toml` inventory so it protects
   the new references.
8. Write and validate a temporary BLS Type #1 entry.
9. Publish the final BLS entry filename **last**. This is the externally visible
   bootability commit point.
10. Mark the transaction committed and release locks.

A cross-filesystem rename from Physical Storage staging to XBOOTLDR is not
assumed atomic. Copy to a temporary file on XBOOTLDR, synchronize and validate
it there, then publish within XBOOTLDR.

A crash before BLS publication may leave harmless staged or unreferenced files;
the journal and inventory must protect anything needed for recovery. A crash
after BLS publication requires recovery to validate the BLS entry, inventory,
and exact artifact bytes before deciding whether the transaction committed.

## 9. Removal and GC ordering

For removal, Admin first records a recoverable removal transaction, then removes
the owned BLS entry so it can no longer be selected. Only after BLS removal is
durable may Admin remove that Deployment's inventory association. Artifacts
remain protected by the inventory until that association is removed. An artifact
is collected only when no remaining Deployment inventory entry, transaction,
runtime protection, or required BootStore reference needs it.

This order deliberately favors a harmless leaked artifact over a BLS entry
pointing to missing boot resources after a crash.

GC phases are: load and validate the per-Sysroot inventory; collect runtime,
next-boot, retained, pinned, recovery, and transaction roots; verify listed BLS
entries; compute artifact references from the inventory; revalidate the
generation/lock; remove only resources whose ownership and unreferenced state
are proven. Unknown BLS files and foreign Sysroot namespaces are preserved.

For multi-disk BootStore sets, GC uses the union of references across all
required stores. If a required store cannot be inspected or its generation is
stale, affected resources are retained and destructive collection is skipped.

## 10. Locking and multi-Sysroot coordination

Admin requires a cross-process Sysroot lock for mutations, activation, recovery,
and GC. Because several Sysroots share one XBOOTLDR and one BLS directory, boot
publication/removal also requires a short-lived BootStore-scoped coordination
lock to serialize shared-filesystem directory updates across installations.

The lock authority must not be a lock file on VFAT. Use a host runtime lock
coordinator (for example a stable lock file under `/run/lock` keyed by BootStore
identity) and validate its behavior in online and offline management
environments. The exact primitive and public Rust API remain implementation
choices. Repository locking remains owned by Ostrya.

## 11. Security requirements

- Validate XBOOTLDR GPT type, PARTUUID, filesystem UUID, same-disk relationship
  to ESP, and mount source before every mutation.
- Never trust a mount solely because it appears at `/sysroot/boot`.
- Use dirfd-relative operations and no-follow path resolution; reject traversal
  and non-regular artifact files.
- Handle VFAT case-insensitivity, restricted names, and regular-file/directory
  constraints.
- Mount ESP and XBOOTLDR from Linux with the UAPI-required restrictions
  (`MS_NOEXEC`, `MS_NODEV`, `MS_NOSUID`, and `MS_NOSYMFOLLOW`). A Boot Manager
  that cannot operate with this standard mount profile is not supported unless
  an explicit owner-approved compatibility exception is documented.
- Validate regular-file type, safe paths, supported formats, target
  architecture, compatibility evidence, and content digests before publication.
  Cryptographic authentication is a separate unresolved requirement for the
  raw-artifact baseline.
- Authentication of the separately stored kernel and initramfs, BLS text, and
  `options` requires a separately defined trust chain. A digest in mutable
  inventory is not proof of authenticity.
- A Sysroot may delete only resources whose ownership it positively proves.

## 12. Multi-disk behavior

For a single-disk installation, one ESP/XBOOTLDR pair is used. If a Sysroot
spans multiple disks and must boot from any of them, every bootable disk's
ESP/XBOOTLDR pair is a required BootStore member. Admin publishes the same
Sysroot's bootable Deployment set to each required XBOOTLDR, and GC computes
liveness from the union across the set.

A missing required BootStore, failed write to a present store, or inconsistent
generation prevents GC from declaring resources orphaned. The implementation
must report degraded boot redundancy and require repair/synchronization.

## 13. Remaining specification work

The following details are not settled by the architecture: State/Deployment path
grammar; exact XBOOTLDR `deployment.toml`, State `deployments.toml`, and
transaction journal schemas and update/handoff protocol (OQ-035); artifact IDs
and canonical filenames; artifact-authentication/key lifecycle; kernel
command-line grammar and BLS options integrity; exact lock primitive; VFAT
fsync/rename/crash matrix; multi-disk discovery and synchronization
implementation; and tested Boot Manager versions.
