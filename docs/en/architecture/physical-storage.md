# Physical Storage and Sysroot Model {#physical-storage-sysroot}

## Purpose

Physical Storage is the persistent on-disk filesystem context managed by
Ostrya-admin and discovered by Ostrya-bootup. It contains the installation
metadata, State and Deployment data, and the Ostrya repository required to
assemble and maintain the system.

It must be distinguished from the Logical Root mounted from the Composefs
image during boot.

## Agreed top-level layout

The current conceptual layout at rest is:

```text
Physical Storage
├── boot/
├── state/
└── ostrya/
    └── repo/
```

This is the agreed top-level model, not yet the complete path-level storage
ABI. The exact internal hierarchy, metadata locations, permissions, and
partition relationships belong in the Storage Layout specification.

The `ostrya/repo/` directory is the repository location used by the
installation-management architecture. The repository's internal object
layout remains owned by Ostrya and must not be redefined by Ostrya-admin.

## UEFI and boot filesystems

The project currently supports UEFI firmware only. The `boot/` directory
is part of the system's Physical Storage layout; it is not synonymous with
the EFI System Partition.

The ESP is a separate EFI filesystem and is mounted into the running
system at its designated mount point. The design must distinguish:

- the system's `/boot` directory;
- the UAPI `$BOOT` filesystem concept;
- the EFI System Partition (ESP);
- an optional Extended Boot Loader Partition (XBOOTLDR);
- the runtime mount points through which those filesystems are accessed.

BLS Type #1 entries and EFI artifacts must be placed where the applicable
UAPI specifications and the selected Boot Manager's verified capabilities
require them. This architecture does not prematurely assign every artifact
to the ESP or assume that the ESP is the Physical Storage filesystem.

References:
[UAPI Linux File System Hierarchy](https://uapi-group.org/specifications/specs/linux_file_system_hierarchy/)
and [UAPI Boot Loader Specification](https://uapi-group.org/specifications/specs/boot_loader_specification/).

## Sysroot and runtime visibility

Ostrya-admin manages the Physical Storage as a Sysroot context. It must
support opening and managing an installation while it is not booted, as
well as operating on the running installation under appropriate online
safety rules.

The intended boot model mounts the Physical Storage during initramfs
preparation and preserves access to it through the runtime `/sysroot`
arrangement after the root transition. `/sysroot` is a runtime mount
location; it must not be confused with a requirement that a literal
directory named `sysroot` be present at the top level of the powered-off
filesystem.

The exact mount propagation, read/write policy, mount flags, and ownership
of runtime modifications remain open for the detailed storage and boot
specifications.

## Filesystem portability

The architecture must not require Btrfs-specific subvolumes, snapshots, or
other filesystem-only features as a condition of correctness.

The explicit compatibility targets include ext4 and Btrfs. Additional
filesystems may be supported if they provide the required semantics. The
implementation must define and test its assumptions about atomic rename,
durability and `fsync`, directory operations, permissions, extended
attributes, ACLs, OverlayFS upper/work requirements, and locking.

Where a required operation cannot be implemented safely on a supported
filesystem, the limitation must be explicit rather than hidden behind a
filesystem-specific assumption.

## Storage ownership

Ostrya owns the internal repository representation under `ostrya/repo/`.
Ostrya-admin owns the system-level organization and lifecycle of State and
Deployment metadata, configuration upper directories, and boot-entry
references. Ostrya-bootup consumes the data required to assemble the selected
root and must follow the storage contract.

## Open specification topics

The following are intentionally not finalized here:

- complete directory tree below `state/`, `boot/`, and `ostrya/`;
- stable identifiers and directory naming;
- ESP and XBOOTLDR discovery and mount policy;
- exact BLS entry and artifact placement;
- runtime `/sysroot` mount flags and write policy;
- filesystem feature requirements and durability protocol;
- storage migration and cross-device State transfer.
