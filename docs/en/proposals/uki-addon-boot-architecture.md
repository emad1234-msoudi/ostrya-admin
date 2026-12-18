# Deferred UKI and PE Addon Boot Architecture {#uki-addon-boot-architecture}

## Status and authority

**Status: Historical architecture proposal — deferred; not planned for current
development.**

This document preserves the complete UKI + PE Addon design previously selected
for Ostrya. It is retained for architectural history, future comparison, and
possible reconsideration. It is not the current boot-artifact baseline, not an
accepted implementation requirement, and not a commitment or roadmap item.

The current accepted baseline is conventional Kernel and Initramfs artifacts
referenced through BLS Type #1 `linux` and `initrd`; see
[ADR-008](../decisions/adr-008-conventional-kernel-initramfs.md). The previous
decision is preserved as [superseded
ADR-004](../decisions/adr-004-boot-artifact-architecture.md).

## 1. Original goals

The earlier design pursued two related goals:

- Keep Kernel and Initramfs artifacts independently managed and reusable across
  Deployments.
- Use UEFI PE/COFF signing and UKI/PE Addon mechanisms so the kernel and
  initramfs could each be authenticated as signed boot artifacts.

The design also aimed to retain Deployment-specific command-line options in the
BLS entry rather than embedding them in the kernel UKI.

## 2. Three-layer architecture

The historical model had three layers:

1. **Kernel UKI:** a PE/COFF UEFI application containing the Linux kernel
   payload.
2. **Initramfs PE Addon:** a separate PE/COFF UEFI application containing the
   initramfs resource.
3. **Deployment Boot Entry:** a BLS Type #1 entry associating one Deployment
   with one Kernel UKI and one Initramfs Addon.

A Deployment could share its Kernel UKI with other Deployments while using a
different Initramfs Addon. Either artifact could also be shared independently
when the complete identity and compatibility policy allowed it.

## 3. Kernel UKI profile

The historical Ostrya profile used a minimal Kernel UKI with exactly one
UAPI-defined payload section, `.linux`. Required PE/COFF and EFI-stub structural
sections remain part of the executable; “exactly one” referred to the UAPI
payload section, not the entire PE image.

The project profile omitted optional UKI payload sections including `.osrel`,
`.uname`, `.cmdline`, and `.initrd`. In particular, command-line configuration
was not embedded in this Kernel UKI, and the initramfs was supplied separately.

UAPI.5 defines the UKI format and its required `.linux` section. The project's
minimal section profile was stricter than the general UAPI definition.

## 4. Initramfs PE Addon profile

The historical Initramfs Artifact was a PE Addon containing exactly one UAPI
resource section, `.initrd`. Required PE/COFF and EFI-stub structural sections
were not excluded by that payload-section count.

The profile omitted `.linux`, `.uname`, `.cmdline`, and other optional resource
sections. The initramfs payload was supplied to the UKI stub through the PE
Addon mechanism defined by UAPI.5.

The former Ostrya profile deliberately omitted `.uname` from both files.
Compatibility therefore had to be established by Admin from build inputs and
external compatibility metadata; the conditional UAPI `.uname` matching behavior
was not the project's matching mechanism.

## 5. Historical BLS association

The former Type #1 profile used:

~~~ini
title Ostrya - Deployment <deployment-id>
architecture x64
uki /ostrya/<sysroot-uuid>/artifacts/kernels/<kernel-artifact>.efi
extra /ostrya/<sysroot-uuid>/artifacts/initrds/<initrd-artifact>.addon.efi
options rd.ostrya.sysroot=<sysroot-uuid> rd.ostrya.deployment=<deployment-id>
~~~

UAPI.1 defines `uki` and `extra`; its `extra` definition recognizes `.addon.efi`
as a PE Addon suffix and limits this resource type to entries using `uki` or
`uki-url`. UAPI permits multiple `extra` keys. The historical Ostrya profile
constrained the association to one Kernel UKI and one Initramfs Addon.

This was a UAPI-based project profile, not a claim that every BLS consumer
implemented the complete combination identically.

## 6. Historical signing and security model

The former design assigned Admin responsibility for signing both finalized PE
artifacts before publication and verifying them against the configured Secure
Boot policy.

The intended benefit was that the Kernel UKI and Initramfs Addon each had a PE
signature protecting their respective contents. The design did not make the BLS
text or its `options` immutable or authenticated automatically. It also did not
by itself solve key enrollment, key custody, rotation, revocation,
anti-rollback, or compromised-key response.

A signed UKI and signed Addon would need to be accepted by the actual EFI stub
and platform trust configuration. Signing files without proving that the boot
chain verifies them before use would not establish the intended guarantee.

## 7. EFI stub and Boot Manager integration

The historical design depended on a complete, tested handoff:

1. The external Boot Manager parses the Type #1 entry.
2. It loads the referenced Kernel UKI.
3. It makes the referenced `.addon.efi` resource available according to the
   supported UAPI/Boot Manager integration.
4. The UKI EFI stub discovers and processes the PE Addon according to UAPI.5.
5. The stub supplies the kernel and effective initrd to the Linux kernel.
6. The kernel enters initramfs with the Deployment-specific BLS command line.

UAPI.5 describes PE Addon semantics and EFI-stub processing. That does not, by
itself, prove that every Boot Manager discovers and hands off a PE Addon
referenced by a Type #1 `extra` line. The exact Boot Manager and EFI stub
versions would have required conformance tests.

## 8. Artifact storage, identity, and GC

The historical design reused the current per-Sysroot XBOOTLDR namespace:

~~~text
$BOOT/ostrya/<sysroot-uuid>/artifacts/
├── kernels/
│   └── <kernel-artifact>.efi
└── initrds/
    └── <initrd-artifact>.addon.efi
~~~

Kernel UKIs and PE Addons had independent artifact identities and could be
shared by multiple Deployments within one Sysroot when complete signed identity,
architecture, compatibility evidence, and signing policy matched. The initial
storage policy prohibited cross-Sysroot sharing.

The per-Sysroot `deployment.toml` inventory mapped each Deployment to its BLS
entry and exact artifact references. GC protected shared artifacts until no
Deployment, transaction, recovery record, runtime protection, or required
BootStore referenced them.

The historical design retained the same publication safety order: publish and
verify artifact bytes, update the authoritative inventory, then publish the
final BLS entry last. Detached XBOOTLDR operation staged artifacts under
Physical Storage `ostrya/boot-staging/`; the unmounted Physical Storage `boot/`
directory was never a fallback store.

## 9. Advantages considered

- Independent Kernel UKI and Initramfs Addon identities.
- Reuse of a Kernel UKI across Deployments with different initramfs
  requirements.
- PE signature verification for both the kernel-containing image and the
  separate initramfs-containing Addon, when the complete boot chain enforces the
  signatures.
- Use of UAPI-defined UKI and PE Addon formats rather than a project-invented
  container.
- Potential integration with measured-boot and TPM-related UKI facilities,
  subject to a separately designed and tested policy.

These were potential architectural benefits, not proof that the design was
operationally secure or interoperable.

## 10. Costs and reasons for deferral

The design added several responsibilities to the current implementation
baseline:

- construction and validation of PE/COFF images and exact payload-section
  profiles;
- separate signing and verification workflows;
- key policy, signature lifecycle, and artifact identity complexity;
- EFI-stub Addon discovery and compatibility constraints;
- Boot Manager-specific handoff and conformance testing;
- more detailed failure and recovery cases for a multi-artifact boot;
- no automatic authentication of BLS text or command-line options.

The project owner chose conventional Kernel and Initramfs artifacts for current
development because retaining UKI solely as an architectural feature did not
justify these additional layers at this stage.

## 11. Conditions for reconsideration

This design may be reconsidered only through a new owner-approved decision.
Useful evidence would include:

- a concrete requirement for the UKI/PE Addon security or measured-boot
  properties;
- a version-pinned Boot Manager and EFI stub combination with reproducible
  tests;
- a complete trust-chain design covering BLS metadata and command-line
  selection;
- a comparison showing that the security and lifecycle benefits justify PE
  build/signing and recovery complexity;
- a migration plan from conventional `linux`/`initrd` entries and raw artifact
  inventory.

No implementation work is currently planned.

## 12. References

- [UAPI.1 Boot Loader
  Specification](https://uapi-group.org/specifications/specs/boot_loader_specification/)
  — Type #1 `uki` and `extra` semantics, including the recognized `.addon.efi`
  suffix.
- [UAPI.5 Unified Kernel
  Images](https://uapi-group.org/specifications/specs/unified_kernel_image/) —
  UKI components, PE Addons, and EFI-stub resource processing.
- [UAPI UKI reference in this ADS](../references/uapi-uki.md) — pinned source
  review and claim boundaries.
- [UAPI BLS reference in this
  ADS](../references/uapi-boot-loader-specification.md).
