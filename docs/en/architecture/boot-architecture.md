# Boot Architecture {#boot-architecture}

## Scope and firmware

The supported firmware architecture is UEFI only. Legacy BIOS and CSM are
not current targets.

The boot chain consists of UEFI firmware, an external bootloader, a UAPI
boot entry, a Kernel UKI, an Initramfs PE Addon, and Ostrya-bootup running
in the initramfs environment.

Ostrya-admin and Ostrya-bootup must not install, build, patch, replace, or
modify the bootloader binary or its private configuration. Ostrya-admin
does manage the project's boot entries and deployment-associated artifacts
according to UAPI. The external bootloader may be systemd-boot, Visor, or
another implementation, provided its relevant behavior is verified.

## Artifact separation

The design treats three identities independently:

1. Kernel UKI artifact.
2. Initramfs PE Addon artifact.
3. Deployment selected for this boot.

A Deployment references one Kernel UKI and one Initramfs Addon under the
current project policy. Artifacts may be shared by Deployments when their
identity and compatibility requirements permit it.

```mermaid
flowchart TD
    A["Deployment A"] --> K["Kernel UKI K1"]
    A --> I1["Initramfs Addon I1"]
    B["Deployment B"] --> K
    B --> I2["Initramfs Addon I2"]
    C["Deployment C"] --> K2["Kernel UKI K2"]
    C --> I1
```

## UAPI Type #1 entries

UAPI.1 defines Type #1 entries in `$BOOT/loader/entries/`. The `uki`
key references a UKI. The `extra` key references additional resources;
UAPI explicitly recognizes `.addon.efi` PE Addons when `uki` or
`uki-url` is set. The key may appear more than once.

This is specified by UAPI and is not a systemd-boot-only extension. See
[UAPI.1 Boot Loader Specification](https://uapi-group.org/specifications/specs/boot_loader_specification/)
and [UAPI.5 Unified Kernel Images](https://uapi-group.org/specifications/specs/unified_kernel_image/).

Illustrative entry:

```ini
title Ostrya - Deployment <deployment-id>
version <kernel-version>
uki /EFI/Ostrya/Kernels/<kernel-id>.efi
extra /EFI/Ostrya/Initramfs/<initramfs-id>.addon.efi
options rd.ostrya.deployment=<deployment-id>
```

This is not yet a finalized entry template. Artifact paths, partition
placement, filenames, and key constraints must be checked against the
selected UAPI revision.

## Kernel UKI and Initramfs Addon policy

The current project design intends:

- UKI contains the kernel payload in `.linux`.
- Base UKI omits `.initrd` and `.cmdline`.
- PE Addon contains the initramfs payload in `.initrd`.
- PE Addon does not contain `.linux`.
- Kernel compatibility metadata, including the planned `.uname`
  relationship, is validated.
- BLS `options` carries the Deployment ID.

These are project policies and must be validated against UAPI.5 and the
actual bootloader/stub integrations. UAPI format support alone does not
prove every bootloader implements the required PE Addon behavior.

## Artifact identity and sharing

The artifact specification must distinguish payload hashes from whole-file
PE hashes and metadata/signature identity. A matching `.linux` or
`.initrd` payload hash alone does not prove two PE files are interchangeable.
Architecture, metadata, compatibility, section layout, and signature policy
must participate in deterministic reuse decisions.

## Selection contract

BLS defines entry format and discovery conventions; it does not by itself
provide a universal persistent-default-selection API. Ostrya-admin must
provide an explicit integration contract for making a prepared Deployment
the intended next-boot choice without editing bootloader-private
configuration. Writing a BLS file alone must not be described as selecting
it by default.

## Protection and GC

The protected reference graph includes the booted Deployment, next-boot
selection, retained and pinned Deployments, in-progress operations, BLS
entries, UKIs, Addons, Commits, Composefs image objects, and required
repository objects.

Removing one Deployment removes only its own references. Shared artifacts
remain until no protected reference requires them.

## Boot success

Boot success is defined at the boundary of Ostrya-bootup: its required boot
procedure and root assembly must complete successfully, including the root
transition. It does not assert that every later userspace service started
successfully.

The durable success marker and its exact write point remain to be specified.

## Open items

- Exact UAPI revision and PE Addon compatibility tests.
- Artifact paths and ESP/XBOOTLDR placement.
- UKI/Addon section, metadata, hash, and signature rules.
- Bootloader-neutral next-boot selection integration.
- Secure Boot and BLS integrity threat model.
- Success marker and boot-count/fallback behavior.
