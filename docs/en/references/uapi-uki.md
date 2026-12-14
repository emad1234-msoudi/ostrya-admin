# UAPI Unified Kernel Image Reference {#uapi-uki-reference}

## Review record

- **Last reviewed:** 2026-12-14.
- **Version/revision:** UAPI.5 version 1.0 (Initial Release); specification
  repository snapshot `791eb86a3b8636e0a8b21f714dcd822e7c459610` (2026-12-14).
  [Pinned
  source](https://github.com/uapi-group/specifications/blob/791eb86a3b8636e0a8b21f714dcd822e7c459610/specs/unified_kernel_image.md).
- **Exact source locations:** “UKI Components” (required `.linux` and optional
  sections); “PE Addons” (Addon requirements, `.initrd` application, and
  `.uname` matching); “Security” (PE signing and authentication).
- **Claim boundary:** section requirements and Addon semantics are attributed to
  UAPI.5. Ostrya's exact-one-section profiles and signing responsibilities are
  stricter project policy, not general UAPI requirements.

## Source and scope

Primary source: [UAPI.5 Unified Kernel
Images](https://uapi-group.org/specifications/specs/unified_kernel_image/).

UAPI.5 defines UKIs and PE Addons as PE/COFF EFI application images with named
sections. The section rules below are external requirements; Ostrya's stricter
artifact profile is project policy.

## UKI requirements

A UKI contains a UEFI boot stub and the Linux kernel in the .linux section.
UAPI.5 identifies .linux as the required section for an image to qualify as a
UKI. Other sections include optional .osrel, .cmdline, .initrd, .ucode, .splash,
.dtb, .dtbauto, .sbat, .pcrsig, and .pcrpkey resources.

## PE Addon requirements

A PE Addon is a separate PE UEFI application image used to extend a UKI with
additional resources. It must not contain .linux. It must contain at least one
recognized resource section, such as .cmdline, .dtb, .dtbauto, .ucode, or
.initrd.

The specification describes how Addon sections are applied. In particular,
.initrd content is appended to the regular initrds passed to the kernel. If both
the UKI and an Addon contain .uname sections, they must match exactly for the
Addon to be accepted under the specified behavior.

## Ostrya project profile

The project baseline uses a Kernel UKI and a separate Initramfs PE Addon. The
Kernel UKI contains exactly `.linux`; it omits `.osrel`, `.uname`, `.initrd`,
and `.cmdline`. The Initramfs Addon contains exactly `.initrd` and omits
`.linux`, `.uname`, `.cmdline`, and other optional sections. Architecture
metadata remains in BLS rather than being duplicated in a UKI section.
Ostrya-admin validates kernel/initramfs compatibility using build inputs and
external compatibility data, then signs both finalized PE artifacts before
publication.

These project-specific section rules must be validated against the actual EFI
stub/Addon consumer and Secure Boot configuration. UAPI.5 alone does not prove
every Boot Manager loads an Addon referenced by a Type #1 entry.

## Security notes

UAPI.5 describes PE authentication and optional SBAT/PCR-related sections.
Ostrya-admin is responsible for signing both finalized PE artifacts before
publication. The project must separately define signing trust roots, key
custody, rotation and revocation, PCR measurement, BLS text integrity, and
command-line trust. A signed UKI or Addon does not automatically authenticate a
mutable BLS entry or all external selection state.
