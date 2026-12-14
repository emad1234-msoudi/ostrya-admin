# UAPI Boot Loader Specification Reference {#uapi-bls-reference}

## Review record

- **Last reviewed:** 2026-12-14.
- **Version/revision:** UAPI.1 version 1.0 (Initial Release); specification
  repository snapshot `791eb86a3b8636e0a8b21f714dcd822e7c459610` (2026-12-14).
  [Pinned
  source](https://github.com/uapi-group/specifications/blob/791eb86a3b8636e0a8b21f714dcd822e7c459610/specs/boot_loader_specification.md).
- **Exact source locations:** “Type #1 Boot Loader Specification Entries” —
  especially the `uki`, `architecture`, and `extra` key definitions, including
  the `.addon.efi` suffix rule; “The Partitions” and “Mount Points” for
  ESP/`$BOOT` handling (UAPI.1 sections 2–3).
- **Claim boundary:** the key semantics are attributed to UAPI.1. Ostrya's
  one-UKI/one-Addon cardinality, Deployment association, and selection workflow
  are project policy. Boot Manager conformance remains unverified until tested
  against a pinned consumer version.

## Source and scope

Primary source: [UAPI.1 Boot Loader
Specification](https://uapi-group.org/specifications/specs/boot_loader_specification/).

The project uses the Type #1 entry model as its baseline. The project profile is
stricter than the general standard and must be distinguished from UAPI
requirements.

## Type #1 entries and locations

UAPI.1 defines Type #1 entries as text snippets, one .conf file per menu item,
under $BOOT/loader/entries/. When ESP and $BOOT are separate, the specification
describes how boot loaders may enumerate both locations. It also distinguishes
the ESP and XBOOTLDR from the operating system's ordinary /boot directory.

## UKI and PE Addon keys

The Type #1 uki key refers to a Unified Kernel Image and informs the Boot
Manager to apply UKI semantics even though the image is referenced through a
Type #1 entry.

The extra key refers to additional resources. A path ending in .addon.efi is
recognized as a PE Addon reference, applicable when uki or uki-url is set. The
key may appear more than once. This is part of UAPI.1, not an Ostrya invention.

Paths are relative to the root of the filesystem containing the entry. The
project must still validate actual loader behavior.

## Project profile versus standard

The current Ostrya profile proposes one UKI reference through uki and one
Initramfs PE Addon through extra for each Deployment. That cardinality and the
chosen Deployment selector are project policy, not universal BLS rules.

BLS does not provide a universal cross-bootloader API for changing persistent
default selection. Entry creation and next-boot selection are separate
operations in the Ostrya architecture.

## Compatibility boundary

A Boot Manager is compatible only after testing the exact profile, including
uki, extra .addon.efi, command-line composition, path resolution, and Secure
Boot behavior. Support for ordinary linux/efi BLS entries or direct UKI launch
does not prove support for this profile.
