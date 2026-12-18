# Boot Entry Management {#boot-entry-management}

## Purpose and ownership

Ostrya-admin owns the lifecycle of Ostrya's BLS Type #1 entry files. It creates,
validates, publishes, enumerates, updates, and removes only entries whose
ownership is established by the per-Sysroot XBOOTLDR inventory.

This does not make Admin the Boot Manager installer or owner. Installing,
building, internally configuring, updating, replacing, or maintaining the
external Boot Manager, editing its private configuration, and managing firmware
NVRAM BootOrder are outside project scope.

## Entry location and shared ownership

Every supported Ostrya installation uses a mandatory XBOOTLDR. On GPT, XBOOTLDR
is the UAPI `$BOOT` filesystem. All OS installations on the same disk share the
same ESP and XBOOTLDR. Therefore, the standard directory `$BOOT/loader/entries/`
is shared by all installations.

Each Ostrya entry filename includes the stable Sysroot UUID and Deployment ID.
The associated resources live under the owning Sysroot's
`$BOOT/ostrya/<sysroot-uuid>/` namespace. A Sysroot may modify or remove only
its own entries and resources. Filename comparison must account for
case-insensitive filesystems.

## BLS Type #1 profile

Each bootable Deployment has one Type #1 entry in the baseline project profile.
It references one conventional Kernel Artifact through `linux` and one logical
Initramfs Artifact through `initrd`. Because Ostrya is UEFI-only, the `linux`
resource must be an EFI PE kernel image; it is a separate conventional kernel,
not a project-specific UKI. It includes a human-readable `title`,
target `architecture`, and the per-Deployment kernel command line in `options`.

Illustrative only:

~~~ini
title Ostrya - Deployment <deployment-id>
version <kernel-version>
architecture x64
linux /ostrya/<sysroot-uuid>/artifacts/kernels/<kernel-artifact>
initrd /ostrya/<sysroot-uuid>/artifacts/initrds/<initramfs-artifact>
options rd.ostrya.sysroot=<sysroot-uuid> rd.ostrya.deployment=<deployment-id>
~~~

The selector grammar shown is illustrative, not yet a finalized command-line
ABI. Exact field requirements, filename grammar, escaping, and validation are
defined in the BLS and Admin/Bootup specifications. The initial profile uses one
logical initramfs reference; multiple `initrd` lines and their ordering are not
assumed until explicitly specified.

UAPI.1 defines the conventional `linux` and `initrd` resource keys. Its `uki`
and `extra` facilities, including `.addon.efi`, remain valid UAPI mechanisms but
are deferred from the current baseline. The complete former Ostrya UKI design is
preserved in the [deferred architecture
proposal](../proposals/uki-addon-boot-architecture.md).

## Inventory association

The per-Sysroot `deployment.toml` on XBOOTLDR is the authoritative inventory
mapping Deployment IDs to exact BLS filenames and Kernel/Initramfs artifact
identities. Admin loads the inventory first and validates each listed BLS entry
against it. BLS enumeration is for validation and foreign/orphan diagnostics,
not for discovering the authoritative Deployment set.

Unknown entries, entries belonging to other Sysroot UUIDs, and entries not
positively proven to be Ostrya-owned must be preserved.

## Publication and removal

A BLS entry must not become visible before its referenced artifacts are
published, validated, and represented in the per-Sysroot inventory. Publication
order is: artifact bytes, inventory update, temporary BLS write/validation, and
final BLS filename publication last.

Removal uses the reverse safety ordering: record a recoverable transaction,
remove the owned BLS entry first, then remove its inventory association, and
only then allow unreferenced artifacts to become GC candidates. This avoids
leaving a visible boot entry whose artifacts or Deployment metadata have been
removed.

## Next-boot selection

Creating a BLS entry and selecting it for next boot are distinct operations. BLS
defines entry files but does not define a universal API for setting a persistent
default or one-time selection. Admin must use a documented, non-private
interface provided by the selected Boot Manager integration. A Boot Manager
requiring private configuration edits is not compatible with that activation
mode unless the project explicitly changes its boundary.

## Security

The current raw Kernel + Initramfs profile does not by itself authenticate
either artifact. Authentication of the kernel does not automatically
authenticate the separately referenced initramfs. The effective Deployment
selector and BLS `options` must be parsed unambiguously by Bootup and bound to
validated Sysroot and Deployment metadata. The complete artifact and
command-line trust model remains a separate security requirement.

## References

- [UAPI.1 Boot Loader
  Specification](../references/uapi-boot-loader-specification.md)
- [Boot Storage Layout](../specifications/storage-layout.md)
- [BLS Entry Format](../specifications/bls-entry-format.md)
- [Boot Artifact Format](../specifications/boot-artifact-format.md)
- [Deferred UKI and PE Addon Boot
  Architecture](../proposals/uki-addon-boot-architecture.md)
