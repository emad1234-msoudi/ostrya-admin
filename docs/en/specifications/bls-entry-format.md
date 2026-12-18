# BLS Type #1 Entry Format Specification {#bls-entry-format-specification}

## Status and scope

**Status: Draft specification with an owner-confirmed storage profile.** This
document defines Ostrya's Type #1 entry contract and distinguishes UAPI.1
requirements from stricter project policy.

## Location and shared directory

Ostrya requires XBOOTLDR. On GPT, XBOOTLDR is therefore the UAPI `$BOOT`
filesystem. Type #1 entries are stored at:

~~~text
$BOOT/loader/entries/
~~~

The directory must be directly below the root of XBOOTLDR, not under `/EFI/`.
UAPI defines this directory as shared by all OS installations on the same disk.
Ostrya uses unique filenames containing Sysroot UUID and Deployment ID, so two
Ostrya installations can safely publish entries into the same directory.

## Project entry profile

Each bootable Deployment has one Type #1 entry in the baseline project profile.
It includes:

- `title`: human-readable menu label;
- `architecture`: target EFI architecture;
- `linux`: local path to the conventional Kernel Artifact;
- `initrd`: local path to the conventional Initramfs Artifact;
- `options`: kernel command line containing the unambiguous Sysroot and
  Deployment selectors.

Illustrative only:

~~~ini
title Ostrya - Deployment <deployment-id>
architecture x64
linux /ostrya/<sysroot-uuid>/artifacts/kernels/<kernel-artifact>
initrd /ostrya/<sysroot-uuid>/artifacts/initrds/<initramfs-artifact>
options rd.ostrya.sysroot=<sysroot-uuid> rd.ostrya.deployment=<deployment-id>
~~~

The selector grammar is illustrative and is not yet a finalized kernel
command-line ABI. The exact required/optional status of `version`, `machine-id`,
and `sort-key` remains to be specified. Do not invent a machine-id solely to
populate an optional key.

The example shows one logical initramfs reference. Whether the Ostrya profile
permits multiple `initrd` lines, and their ordering/concatenation semantics,
must be specified explicitly before implementation.

## UAPI key semantics

UAPI.1 defines `linux` as the path to the Linux kernel image and `initrd` as a
path to an initrd image. These are the conventional Type #1 resource keys used
by the current Ostrya baseline. Because Ostrya is UEFI-only, the referenced
Linux kernel image must be an EFI PE image; this does not make it a UKI. The
separate initramfs remains referenced through `initrd`.

The `uki` and `extra` keys remain valid UAPI facilities for UKI-based entries,
including the recognized `.addon.efi` suffix for PE Addons when `uki` or
`uki-url` is set. They are not part of the current baseline; their complete
prior Ostrya design is preserved in the [deferred UKI architecture
proposal](../proposals/uki-addon-boot-architecture.md).

UAPI.1 defines `options` as kernel parameters and permits it to appear more than
once. Ostrya's project profile requires one unambiguous effective Deployment
selector and must define duplicate/concatenation behavior in the Admin/Bootup
command-line contract.

## Paths and filenames

Resource paths are interpreted relative to the root of the filesystem containing
the BLS entry. Ostrya uses local paths, not remote resource URLs, in the
baseline profile. Paths must be normalized, must not contain traversal
components, and must resolve to regular files on the same XBOOTLDR as the entry.

UAPI says applications must not assume case-sensitive filesystems. Ostrya must
compare names accordingly while preserving the actual stored casing in emitted
paths.

UAPI recommends BLS filenames from ASCII letters, digits, `+`, `-`, `_`, and
`.`, with a length of 1–255 characters including suffix. Ostrya's filename must
be collision-free under case-insensitive comparison and include the stable
Sysroot UUID and Deployment ID in a bounded encoding.

## Publication and ownership

The per-Sysroot `deployment.toml` inventory on XBOOTLDR is the authoritative
mapping from Deployment to BLS filename and artifact references. Admin loads
that inventory first and validates each listed BLS file. BLS enumeration is used
for consistency checks and foreign/orphan diagnostics, not to discover the
authoritative Deployment set.

Publication order is artifacts, inventory, temporary BLS file, then final BLS
filename last. Removal first removes the owned BLS entry, then drops its
inventory association, and only then makes unreferenced artifacts eligible for
GC.

Unknown or unlisted BLS entries and entries owned by other Sysroots must be
preserved unless a separate reconciliation proves ownership and safe removal.

## Next-boot selection

Creating a BLS entry and selecting it for next boot are distinct. UAPI.1 does
not define a universal interface for persistent default or one-time selection.
Admin must use a documented non-private interface provided by the selected Boot
Manager. Editing Boot Manager-private configuration or firmware NVRAM is outside
the project boundary.

## Security and interoperability

The current `linux` + `initrd` profile does not by itself establish
cryptographic authenticity of either resource. In particular, authentication of
the kernel does not automatically authenticate the separately referenced
initramfs. The trust model for both artifacts, the BLS text, and `options` is
specified separately in [Boot Artifact Format](boot-artifact-format.md) and
remains an open security requirement.

The exact `linux` + `initrd` + `architecture` + `options` combination must pass
a version-pinned Boot Manager conformance test. Visor is a future candidate, not
a proven-compatible mandatory dependency.

## References

- [UAPI.1 Boot Loader
  Specification](../references/uapi-boot-loader-specification.md)
- [Boot Storage Layout](storage-layout.md)
- [Boot Artifact Format](boot-artifact-format.md)
- [Deferred UKI and PE Addon Boot
  Architecture](../proposals/uki-addon-boot-architecture.md)
