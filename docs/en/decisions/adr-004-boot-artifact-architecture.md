# ADR-004: UKI and PE Addon Boot Artifact Architecture {#adr-004}

- **Status:** Superseded
- **Original decision date:** 2026-12-13
- **Superseded by:** [ADR-008: Conventional Kernel and Initramfs Boot
  Artifacts](adr-008-conventional-kernel-initramfs.md)
- **Decision owner:** Project owner

## Context

The boot design needed independently managed kernel and initramfs artifacts
while preserving the ability to associate a Deployment with the exact resources
it requires. The original decision selected UAPI Unified Kernel Images (UKIs)
and PE Addons to keep the kernel and initramfs independently reusable while
using the UEFI PE authentication model.

## Original decision (historical)

The original baseline separated three layers:

1. **Kernel Artifact Layer:** independently stored Kernel UKI files.
2. **Initramfs Artifact Layer:** independently stored PE Addon files.
3. **Deployment Boot Layer:** a BLS Type #1 entry associating a Deployment with
   its Kernel UKI and Initramfs PE Addon.

The project profile used the UAPI Type #1 `uki` key for the Kernel UKI and
`extra` for its PE Addon. The Kernel UKI contained exactly one UAPI payload
section, `.linux`; the PE Addon contained exactly one UAPI resource section,
`.initrd`. Neither artifact included `.osrel`, `.uname`, or `.cmdline`. The BLS
entry carried target `architecture` and the kernel command line through
`options`. Ostrya-admin was assigned responsibility for signing both finalized
PE artifacts before publication. Multiple Deployments could share artifacts when
the full compatibility and identity policy permitted it.

This was an Ostrya-specific profile built on UAPI.1 and UAPI.5 facilities. It
was not a claim that every Boot Manager supported the exact `uki` +
`extra *.addon.efi` combination.

## Alternatives considered at the time

- Embed kernel and initramfs together in one non-modular UKI per Deployment.
- Use raw kernel plus conventional initrd BLS `linux`/`initrd` fields.
- Treat a PE Addon as a project-invented non-standard file.

The UKI + Addon model was selected to explore independent artifact lifecycle
while using standardized PE Addon and Secure Boot mechanisms.

## Why this decision was superseded

During subsequent architecture review, the project owner chose to keep the
current implementation baseline simpler and closer to conventional
kernel/initramfs management. The UKI + PE Addon design introduced additional PE
construction, section-profile, signing, EFI-stub handoff, interoperability, and
validation concerns. Those costs were not justified for the current development
stage merely by retaining UKI in the architecture.

The current baseline therefore uses conventional Kernel and Initramfs artifacts
referenced through BLS `linux` and `initrd`. This supersession does not
invalidate UAPI UKI/PE Addon facilities or erase the earlier design. The
complete former architecture, including its rationale, structure, security
model, integration requirements, and trade-offs, is retained as a deferred
historical proposal at [Deferred UKI and PE Addon Boot
Architecture](../proposals/uki-addon-boot-architecture.md).

## Consequences of the historical decision

The original profile required version-pinned testing of the actual Boot Manager
and EFI stub together. A PE signature on each artifact did not authenticate the
mutable BLS entry or its `options`. Artifact identity, signing-key trust and
lifecycle, SBAT/PCR policy, and supported consumer versions remained open.

These are historical consequences of the superseded profile, not requirements of
the current raw-artifact baseline.

## Related documents

- [ADR-008: Conventional Kernel and Initramfs Boot
  Artifacts](adr-008-conventional-kernel-initramfs.md)
- [Current Boot Artifact Format](../specifications/boot-artifact-format.md)
- [Deferred UKI and PE Addon Boot
  Architecture](../proposals/uki-addon-boot-architecture.md)
- [UAPI BLS reference](../references/uapi-boot-loader-specification.md)
- [UAPI UKI reference](../references/uapi-uki.md)
