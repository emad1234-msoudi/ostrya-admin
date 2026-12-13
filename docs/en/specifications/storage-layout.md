# Physical Storage Layout Specification {#storage-layout-specification}

## Status and scope

**Status: Draft specification.** This document turns confirmed top-level
storage decisions into a storage contract. Directory names and relationships
explicitly marked TBD are not a frozen on-disk ABI.

## Confirmed top-level layout

The Physical Storage filesystem has these required top-level areas:

~~~text
Physical Storage/
├── boot/
├── state/
└── ostrya/
    └── repo/
~~~

- `state/` owns State and Deployment management data.
- `ostrya/repo/` is the installation's repository location. Ostrya owns
  the internal layout and object semantics below it.
- `boot/` is a Physical Storage directory, not automatically the ESP,
  XBOOTLDR, or UAPI `$BOOT` filesystem.
- The runtime Composefs root is distinct from Physical Storage.

## State-owned areas

Each State has exactly one independent persistent `var/` area, shared
by all Deployments belonging to that State. Different States do not share
it, and `var/` is not created per Deployment.

Each State also has one `.etc-work/` directory reserved for the active
Deployment's `/etc` OverlayFS mount. It is State-scoped, not user data,
and must not be used by concurrent OverlayFS mounts.

Each Deployment has its own `etc/` upper directory and one
`deploy.toml` metadata file. The lower layer is `/usr/etc` from the
selected Composefs image.

## Proposed directory mapping

The following tree is the proposed path mapping for these confirmed roles.
The exact State and Deployment path ABI remains to be ratified.

~~~text
Physical Storage/
├── boot/
├── state/
│   └── <state-id>/
│       ├── var/
│       ├── .etc-work/
│       └── deployments/
│           └── <deployment-id>/
│               ├── deploy.toml
│               └── etc/
└── ostrya/
    └── repo/
~~~

The State and Deployment directory names must resolve unambiguously to
their metadata identities. Path components must never be constructed
from unchecked input. The final identifier grammar and path-encoding
rules are specified in [Deployment Identity](deployment-identity.md).

This proposed hierarchy does not permit moving repository internals or
placing State data inside a Deployment directory.

## UEFI boot filesystems

The project is UEFI-only. These concepts are distinct:

- Physical Storage's `boot/` directory;
- the UAPI `$BOOT` filesystem;
- the EFI System Partition (ESP);
- an optional Extended Boot Loader Partition (XBOOTLDR);
- runtime mount points such as `/boot` and `/efi`.

Under UAPI.1, `$BOOT` is XBOOTLDR when present on GPT, otherwise
the ESP. UAPI recommends mounting `$BOOT` at `/boot`; when both
XBOOTLDR and ESP exist, the ESP should be mounted at `/efi`.
Operating systems write Type #1 entries to `$BOOT`. Physical Storage's
`boot/` must not be assumed to be that filesystem.

The exact partition discovery, mount arrangement, and relationship
between Physical Storage's `boot/` and UAPI partitions remain TBD.

Reference: [UAPI.1 — partitions and mount points](https://uapi-group.org/specifications/specs/boot_loader_specification/).

## Boot entry and artifact placement

The project BLS profile stores Type #1 snippets under
`$BOOT/loader/entries/`. The UKI and each referenced PE Addon must
resolve relative to the root of the filesystem containing the snippet.
The baseline profile places the UKI and Addon on that same boot
filesystem.

The exact directory names for the Kernel Artifact and Initramfs
Artifact layers are TBD. Entry files and referenced artifacts must be
published and removed as a consistent reference set. See
[Boot Artifact Format](boot-artifact-format.md) and
[BLS Entry Format](bls-entry-format.md).

## Filesystem requirements

The explicit compatibility targets are ext4 and Btrfs. Correctness must
not depend on Btrfs subvolumes, snapshots, or other Btrfs-only features.

The filesystem profile must provide the semantics required by actual
operations, including ownership, permissions, required extended
attributes, OverlayFS upper/work support, atomic publication and
durability, locking, and safe cleanup after interruption.

OverlayFS requires `upperdir` and `workdir` to be on the same
filesystem. The State-level `.etc-work/` placement must therefore
share a filesystem with every Deployment `etc/` upper in that State.
A layout that puts them on different filesystems is invalid.

References: [Linux OverlayFS documentation](https://docs.kernel.org/filesystems/overlayfs.html),
[UAPI.9 — Linux File System Hierarchy](https://uapi-group.org/specifications/specs/linux_file_system_hierarchy/).

## Mount and write policy

This document does not prescribe final mount flags or whether Physical
Storage is initially mounted read-only, read-write, or through a staged
arrangement. Bootup needs writable State data where required, while
repository reads and metadata validation must not silently mutate
persistent state.

The final policy must cover offline administration, online
administration, early boot, runtime `/sysroot` visibility, and recovery.

## Required invariants

1. A State's `var/` is unique to that State and shared by its Deployments.
2. A Deployment's `etc/` upper is private to that Deployment.
3. A State's `.etc-work/` is used only for the active etc overlay.
4. `upperdir` and `workdir` are on the same filesystem.
5. Concurrent overlays do not share or overlap the same upper/work paths.
6. Ostrya owns the repository's internal format.
7. Physical Storage's `boot/` is not conflated with ESP, XBOOTLDR,
   or `$BOOT`.
8. Boot-entry resources remain valid for every protected Deployment.

## Open items

- Ratification of the proposed State/Deployment directory mapping.
- Final State ID and Deployment ID path grammar.
- Exact role and contents of Physical Storage's `boot/`.
- ESP/XBOOTLDR discovery, mount points, and partition policy.
- Filesystem feature/version matrix for ext4 and Btrfs.
- Atomic write, fsync, rename, and crash-recovery requirements.
- Physical Storage runtime `/sysroot` mount graph and write policy.
