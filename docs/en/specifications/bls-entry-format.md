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
It must include:
- `title`: human-readable menu label;
- `architecture`: target EFI architecture;
- `uki`: local path to the Kernel UKI;
- exactly one `extra`: local path to the Initramfs PE Addon ending in
  `.addon.efi`;
- `options`: kernel command line containing the unambiguous Sysroot and
  Deployment selectors.

Illustrative only:

~~~ini
title Ostrya - Deployment <deployment-id>
architecture x64
uki /ostrya/<sysroot-uuid>/artifacts/kernels/<kernel-artifact>.efi
extra /ostrya/<sysroot-uuid>/artifacts/initrds/<initrd-artifact>.addon.efi
options rd.ostrya.sysroot=<sysroot-uuid> rd.ostrya.deployment=<deployment-id>
~~~

The selector grammar is illustrative and is not yet a finalized kernel
command-line ABI. The exact required/optional status of `version`, `machine-id`,
and `sort-key` remains to be specified. Do not invent a machine-id solely to
populate an optional key.

## UAPI key semantics

UAPI.1 defines `uki` as a Type #1 reference that instructs the Boot Manager to
apply UKI semantics. UAPI.1 defines `extra` for additional resources and
recognizes `.addon.efi` as a PE Addon suffix; it is applicable only when `uki`
or `uki-url` is set. UAPI permits multiple `extra` keys. Ostrya's
exactly-one-Addon rule is project policy.

UAPI.1 defines `options` as kernel parameters and permits it to appear more than
once. Ostrya's project profile requires one unambiguous effective Deployment
selector and must define duplicate/concatenation behavior in the Admin/Bootup
command-line contract.

## Paths and filenames

Resource paths are interpreted relative to the root of the filesystem containing
the BLS entry. Ostrya uses local paths, not `uki-url`, in the baseline profile.
Paths must be normalized, must not contain traversal components, and must
resolve to regular files on the same XBOOTLDR as the entry.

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
inventory association, and only then makes artifacts eligible for GC.

Unknown or unlisted BLS entries and entries owned by other Sysroots must be
preserved unless a separate reconciliation proves ownership and safe removal.

## Next-boot selection

Creating a BLS entry and selecting it for next boot are distinct. UAPI.1 does
not define a universal interface for persistent default or one-time selection.
Admin must use a documented non-private interface provided by the selected Boot
Manager. Editing Boot Manager-private configuration or firmware NVRAM is outside
the project boundary.

## Security and interoperability

A PE signature does not automatically authenticate the mutable BLS text or its
`options`. The selector must be validated by Bootup and bound to the correct
Sysroot and Deployment metadata.

The exact `uki` + `extra *.addon.efi` + `options` combination must pass a
version-pinned Boot Manager/EFI-stub conformance test. Visor is a future
candidate, not a proven-compatible mandatory dependency.

## References

- [UAPI.1 Boot Loader
  Specification](https://uapi-group.org/specifications/specs/boot_loader_specification/)
- [UAPI.5 Unified Kernel
  Images](https://uapi-group.org/specifications/specs/unified_kernel_image/)
- [Boot Storage Layout](storage-layout.md)
- [GC Reference Model](gc-reference-model.md)
