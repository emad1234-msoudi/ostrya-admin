# Boot Architecture {#boot-architecture}

## Purpose and scope

Ostrya uses UEFI boot and Composefs-native root assembly. This document defines
the system-wide partition roles and responsibility boundaries. The exact
on-disk layout and publication protocol are specified in
[Storage Layout](../specifications/storage-layout.md).

XBOOTLDR is mandatory in the supported Ostrya profile. Visor is a possible
future Boot Manager, not a current dependency or a proven-compatible target.

## Partition roles

A supported GPT installation has an ESP and an XBOOTLDR on the same disk:

- **ESP** contains the external Boot Manager executable and its required
  Boot-Manager-specific files. It is mounted at `/efi` when XBOOTLDR is present.
- **XBOOTLDR** is Ostrya's UAPI `$BOOT` filesystem. It contains shared BLS
  Type #1 entries, Kernel UKIs, PE Addons, and per-Sysroot boot metadata. It is
  mounted at `/boot` in the running OS.
- **Physical Storage `boot/`** is the required mount-point directory for
  XBOOTLDR. It appears as `/sysroot/boot` during early boot.
- **Physical Storage** is mounted at runtime `/sysroot`; it also contains
  `state/` and the main Ostrya repository at `ostrya/repo/`.

UAPI makes XBOOTLDR optional in the general standard. Ostrya deliberately
requires it, so there is no fallback to ESP as `$BOOT` in the supported
installation profile.

## Shared-disk multi-installation model

UAPI.1 defines ESP and XBOOTLDR as shared resources for all OS installations on
one disk. Ostrya follows this rule. If two Ostrya installations are installed on
the same disk, they share that disk's ESP and XBOOTLDR; each installation keeps
its own Physical Storage, State data, and repository.

The shared XBOOTLDR has one standard `loader/entries/` directory. Each Ostrya
Sysroot has a stable UUID and owns a separate
`ostrya/<sysroot-uuid>/` namespace for its deployment inventory, boot-success
record, and boot artifacts. Its BLS filenames include both Sysroot UUID and
Deployment ID to avoid collisions. No installation may delete another
Sysroot's namespace or entries.

A multi-disk Sysroot that must boot from more than one disk maintains a
BootStore set: each bootable disk has its own ESP/XBOOTLDR pair and receives
the required entries/artifacts. GC must consider the union of references across
all required BootStores. A missing or stale required BootStore prevents
destructive GC from treating resources absent there as orphaned.

## Boot Manager boundary

Ostrya-admin manages Ostrya-owned BLS Type #1 entry files and referenced boot
artifacts. It does not install, build, patch, internally configure, update,
replace, or maintain the external Boot Manager. It does not manage firmware
NVRAM BootOrder or private Boot Manager configuration.

The architecture is Boot Manager-agnostic. A candidate is supported only after
a version-pinned conformance test demonstrates support for the required BLS
Type #1 `uki`, `extra *.addon.efi`, `architecture`, and `options` behavior.
Visor may become the preferred target after those tests.

## Artifact profile

Each bootable Deployment has a BLS Type #1 entry referencing one Kernel UKI
through `uki` and one Initramfs PE Addon through `extra` ending in
`.addon.efi`. The Kernel UKI contains exactly `.linux`; the Addon contains
exactly `.initrd`. Per-Deployment kernel parameters are carried in BLS
`options`, not an embedded `.cmdline` section.

The Kernel UKI is technically a PE UEFI executable and may be invoked
independently. The Ostrya boot contract nevertheless requires the companion
Addon to provide the initramfs payload. Do not claim that the UKI is technically
non-executable.

## Boot and mount relationship

The external Boot Manager reads the BLS entry and loads the referenced UKI and
Addon. The kernel enters initramfs. Bootup discovers Physical Storage, mounts
it at `/sysroot`, mounts the assigned XBOOTLDR at `/sysroot/boot`, validates
the selected Deployment, resolves the Composefs image through Ostrya, assembles
the final root, preserves the Physical Storage and XBOOTLDR mounts, and
transitions to the final root.

After transition, Physical Storage remains accessible as `/sysroot` and the
same XBOOTLDR is visible as `/boot`. The ESP is separately visible at
`/efi`. The mount lifecycle must cover normal boot and supported soft-reboot
paths.

## Publication and runtime status

Admin stages and validates Kernel UKI and Initramfs PE Addon artifacts before
publishing them to XBOOTLDR. The per-Sysroot `deployment.toml` inventory maps
Deployment IDs to their BLS entry and exact artifact references. It is the
primary source for boot-resource GC; BLS files are checked against this
inventory, not scanned to discover the authoritative Deployment set.

Current Booted identity is runtime evidence under `/run/ostrya/`, published by
Bootup only after successful root transition. Durable last-success information
is recorded separately in `boot-success.toml` on XBOOTLDR. No persistent
Deployment inventory contains a mutable `booted = true` flag.

## Security and failure boundaries

A missing or mismatched XBOOTLDR is a fatal boot/publication condition. There is
no fallback to ESP or the underlying unmounted Physical Storage `boot/`
directory. Secure Boot signatures on PE artifacts do not automatically
authenticate BLS text or its `options`; the BLS integrity and command-line
trust model remains a separate security requirement.
