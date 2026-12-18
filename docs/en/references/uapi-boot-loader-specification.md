# UAPI Boot Loader Specification Reference {#uapi-bls-reference}

## Review record

- **Last reviewed:** 2026-12-16.
- **Specification:** UAPI.1 Boot Loader Specification, version 1.0.
- **Primary source:** [UAPI.1 current
  specification](https://uapi-group.org/specifications/specs/boot_loader_specification/).
- **Relevant locations:** “The Partitions”, “$BOOT Partition Placeholder”,
  “Mount Points”, “Type #1 Boot Loader Specification Entries”, the `uki`,
  `extra`, `options`, and `architecture` keys, “Recommended Directory Layout for
  Additional Files”, and “Locating Boot Entries”.
- **Claim boundary:** UAPI requirements are external facts. Mandatory XBOOTLDR,
  Sysroot UUID namespaces, conventional `linux`/`initrd` baseline, inventory semantics, and
  and publication ordering are stricter Ostrya project policy.

## Partitions and $BOOT

On GPT, UAPI.1 permits an ESP and optionally an XBOOTLDR. XBOOTLDR must be on
the same disk as the ESP. Each partition type may occur only once per disk. UAPI
explicitly states that ESP and XBOOTLDR are shared among all OS installations on
the same disk.

If XBOOTLDR exists, UAPI defines it as `$BOOT`; otherwise the ESP is `$BOOT`.
UAPI recommends mounting `$BOOT` at `/boot` and mounting the ESP at `/efi` when
both exist. From Linux, UAPI specifies restrictive mount flags including
`MS_NOEXEC`, `MS_NODEV`, `MS_NOSUID`, and `MS_NOSYMFOLLOW`.

Ostrya adopts a stricter profile: XBOOTLDR is mandatory, so its `$BOOT` is
always XBOOTLDR. The project follows UAPI's shared-per-disk partition model. The
ESP remains the location for the external Boot Manager; XBOOTLDR contains Ostrya's BLS entries, conventional Kernel/Initramfs artifacts, and per-Sysroot boot metadata.

## Type #1 entries and paths

UAPI.1 places Type #1 `.conf` files in `$BOOT/loader/entries/`, directly under
the filesystem root. It recommends unique filenames to avoid collisions between
OS installations and restricts filename characters to ASCII letters, digits,
`+`, `-`, `_`, and `.`, with a 1–255 character length.

Entry resource paths are rooted at the filesystem containing the entry.
Applications should not assume case sensitivity. Ostrya therefore includes
Sysroot UUID and Deployment ID in its entry names, validates normalized paths,
and treats case-insensitive collisions as conflicts.

## UKI and PE Addon keys

UAPI.1 defines `uki` for a Type #1 entry referencing a UKI. The `extra` key
references additional resources. The recognized `.addon.efi` suffix denotes a PE
Addon and is applicable only when `uki` or `uki-url` is set. Multiple `extra`
keys are allowed by UAPI. These UKI/PE Addon keys describe a deferred architecture in Ostrya; the current baseline uses `linux` and `initrd`.

UAPI.1 defines `options` as kernel parameters and allows multiple occurrences.
Ostrya's command-line profile must define an unambiguous selector and duplicate
handling.

## What UAPI does not decide

UAPI.1 does not require every system to have XBOOTLDR. It does not define
Ostrya's Sysroot UUID namespace, deployment.toml inventory, boot-success record,
transaction journal, artifact GC, lock protocol, or BLS publication ordering.
Those are project-level decisions.

UAPI.1 also does not define a universal API for setting a persistent default
entry or one-time selection. That requires a Boot Manager-specific documented
integration interface.

## Consequences for Ostrya

The standard provides a clean shared boot filesystem for multiple OS
installations on one disk. It does not provide ownership metadata for a
particular operating system's artifact tree. Ostrya therefore uses a per-Sysroot
UUID namespace and a per-Sysroot deployment inventory, while preserving the
standard shared BLS directory.

References:
[UAPI.1](https://uapi-group.org/specifications/specs/boot_loader_specification/),
[UAPI.2](https://uapi-group.org/specifications/specs/discoverable_partitions_specification/).
