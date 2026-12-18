# UAPI Unified Kernel Image Reference {#uapi-uki-reference}

## Review record

- **Last reviewed:** 2026-12-18.
- **Version/revision:** UAPI.5 version 1.0 (Initial Release); specification
  repository snapshot `791eb86a3b8636e0a8b21f714dcd822e7c459610` (2026-12-14).
  [Pinned
  source](https://github.com/uapi-group/specifications/blob/791eb86a3b8636e0a8b21f714dcd822e7c459610/specs/unified_kernel_image.md).
- **Exact source locations:** “UKI Components” (required `.linux` and optional
  sections); “PE Addons” (Addon requirements, `.initrd` application, and
  `.uname` matching); “Security” (PE signing and authentication).
- **Claim boundary:** section requirements and Addon semantics are attributed to
  UAPI.5. The former Ostrya exact-one-section profiles and signing
  responsibilities were stricter project policy, not general UAPI requirements;
  they are deferred and are not part of the current baseline.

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

## Historical Ostrya design (deferred)

The former Ostrya profile used a minimal Kernel UKI containing the `.linux` UAPI
payload section and a separate PE Addon containing the `.initrd` resource
section. It kept the BLS command line outside the UKI and proposed independent
signing of both PE files. This profile was superseded by ADR-008 and is not the
current boot-artifact baseline. Its complete architecture is preserved in the
[deferred UKI and PE Addon
proposal](../proposals/uki-addon-boot-architecture.md).

The former profile was project-specific. UAPI.5 alone does not prove that every
Boot Manager passes a Type #1 `extra` PE Addon to the EFI stub; that exact
integration would have required version-pinned conformance testing.

## Security notes

UAPI.5 describes PE authentication and optional SBAT/PCR-related sections. The
former ADR-004 profile assigned Ostrya-admin responsibility for signing both
finalized PE artifacts before publication. That assignment belongs only to the
superseded UKI/PE Addon proposal and is not a requirement of the current
conventional Kernel + Initramfs baseline. The project must separately define
artifact authenticity, trust roots, key custody, rotation/revocation, BLS text
integrity, and command-line trust. A signed UKI or Addon does not automatically
authenticate a mutable BLS entry or all external selection state.
