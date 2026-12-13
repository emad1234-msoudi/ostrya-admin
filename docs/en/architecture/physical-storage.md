# Physical Storage and Sysroot {#physical-storage}

## Purpose

This document defines the physical filesystem area managed by Ostrya-admin
and accessed by Ostrya-bootup. It is not the final Composefs runtime root.

## Physical layout

The current agreed conceptual layout is:

```text
<physical-storage>/
├── boot/
├── state/
└── ostrya/
    └── repo/
```

These directories exist as part of the persistent on-disk installation
layout. The exact State and Deployment nesting beneath `state/` is not
frozen by this document.

## Sysroot concept

Ostrya-admin exposes a Sysroot-scoped management context representing one
installed system's Physical Storage, repository, States, Deployments,
boot-entry files, artifacts, locks, and transaction state.

The library must support both offline management of an installation mounted
elsewhere and online management of the currently running installation. One
library instance is scoped to one Sysroot context.

The architecture intends to retain access to Physical Storage at
`/sysroot` after root transition. This is an intended runtime arrangement,
not a claim that the powered-off filesystem has a literal top-level
`sysroot/` directory. Exact mount topology and read/write policy remain
unresolved.

## UEFI, boot directory, ESP, and XBOOTLDR

The supported firmware interface is UEFI. Legacy BIOS and CSM are outside
the current support scope.

The Physical Storage `boot/` directory is not synonymous with the EFI
System Partition (ESP). The ESP is a UEFI boot filesystem mounted into the
Linux filesystem hierarchy. An XBOOTLDR partition may also exist.

UAPI.9 recommends mounting the primary `$BOOT` partition at `/boot/`;
when both XBOOTLDR and ESP exist, it recommends mounting the ESP at
`/efi/`. UAPI.1 defines boot-entry locations on the ESP and/or XBOOTLDR.
The project's physical `boot/` directory must be mapped to this arrangement
by the storage and installation design; this document does not assume
`/boot/efi`.

References:
- [UAPI.9 Linux File System Hierarchy](https://uapi-group.org/specifications/specs/linux_file_system_hierarchy/)
- [UAPI.1 Boot Loader Specification](https://uapi-group.org/specifications/specs/boot_loader_specification/)

## Boot entries and artifacts

Ostrya-admin manages the project's UAPI boot-entry snippets and associated
UKI and PE Addon artifacts. It does not install, build, patch, replace, or
modify the bootloader binary or its private configuration.

UAPI.1 defines Type #1 entries under `$BOOT/loader/entries/`. It defines
the `uki` and `extra` keys, including use of `.addon.efi` PE Addons
when `uki` or `uki-url` is set. This is a UAPI interface, not a
systemd-boot-only feature. Referenced artifact paths and partition placement
must satisfy the specification's path and filesystem requirements.

## Filesystem requirements

The design must not depend on Btrfs-only features. ext4 and Btrfs are
explicit targets. Implementation must account for filesystem-specific
semantics, including atomic rename, durability and fsync, permissions,
xattrs, ACLs, security labels, OverlayFS upper/work constraints, locking,
and crash recovery. ESP/VFAT behavior must be treated separately from
ext4/Btrfs.

## libostree reference

libostree's `OstreeSysroot` is a useful reference for a Sysroot-scoped
management object and explicit locking. Its source warns that the object
is not safe for concurrent use by threads or external processes without
external locking:
[ostree-sysroot.c](https://github.com/ostreedev/ostree/blob/main/src/libostree/ostree-sysroot.c).

Ostrya does not adopt OSTree's literal `/ostree/` layout or checkout
representation. OSTree prepare-root is a reference for early-boot
preparation and root transition, not a requirement to reproduce its exact
mount remapping:
[ostree-prepare-root](https://ostreedev.github.io/ostree/man/ostree-prepare-root.html).

## Open items

- Whether Physical Storage `boot/` shares a filesystem with State/repo.
- ESP and optional XBOOTLDR discovery, mount, and partition policy.
- Mapping of physical `boot/` to runtime mount points.
- Runtime `/sysroot` mount flags and write policy.
- Cross-filesystem transaction and recovery design.
