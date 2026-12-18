# ADR-008: Conventional Kernel and Initramfs Boot Artifacts {#adr-008}

- **Status:** Accepted
- **Date:** 2026-12-18
- **Decision owner:** Project owner
- **Supersedes:** [ADR-004: UKI and PE Addon Boot Artifact
  Architecture](adr-004-boot-artifact-architecture.md)

## Context

Ostrya needs independently managed and reusable kernel and initramfs resources,
each associated with a Deployment through a BLS Type #1 entry. The previous
accepted profile wrapped the kernel in a minimal UKI and the initramfs in a PE
Addon. Although based on UAPI facilities, that profile added PE construction,
signing, EFI-stub Addon handoff, and Boot Manager interoperability work to the
current development baseline.

The project owner decided that these additional layers are not justified for the
current development stage. The architecture should retain independent Kernel and
Initramfs artifact identities and Deployment association while using the
conventional BLS resource fields.

## Decision

The current Ostrya baseline uses three layers:

1. **Kernel Artifact Layer:** a conventional Linux kernel image referenced
   through BLS Type #1 `linux`.
2. **Initramfs Artifact Layer:** a conventional initramfs image referenced
   through BLS Type #1 `initrd`.
3. **Deployment Boot Association:** one BLS Type #1 entry associating a
   Deployment with its selected Kernel and Initramfs artifacts and its `options`
   command line.

The current baseline does not require an Ostrya-defined UKI or PE Addon. Because
Ostrya is UEFI-only, the conventional kernel referenced by `linux` must still be
an EFI PE kernel image under UAPI.1; it is not a project-specific UKI. The
initramfs remains a separate artifact referenced by `initrd`.

Published artifacts remain independently identified, independently reusable, and
referenced by the per-Sysroot boot inventory. Multiple Deployments may share
either artifact when byte identity, architecture, compatibility, and project
policy permit it.

The conventional Kernel and Initramfs files are stored under the existing
per-Sysroot XBOOTLDR artifact namespace. The existing Physical Storage,
mandatory XBOOTLDR, staging, publication ordering, inventory authority, and GC
reference model remain in force, with artifact formats and metadata updated to
describe conventional files.

## Security constraint

This decision is a simplification of artifact packaging, not a decision to
abandon Secure Boot or artifact authenticity as security goals. A kernel
authenticated by the boot chain does not automatically authenticate a separately
supplied initramfs. The trust chain for both artifacts, the BLS entry, and the
effective command line remains an explicit security requirement and must not be
claimed as solved by file digests or structural validation alone.

## Alternatives considered

- Keep the minimal Kernel UKI + Initramfs PE Addon profile.
- Package a complete UKI containing both kernel and initramfs for each
  Deployment.
- Use conventional Kernel and Initramfs artifacts referenced by BLS `linux` and
  `initrd`.

The third option is selected for the current baseline because it preserves
independent artifact lifecycle and reuse while reducing format-specific and
boot-chain integration complexity. The UKI + Addon design is retained in a
separate deferred proposal, not planned for current implementation.

## Consequences

- BLS uses `linux` and `initrd` in the current profile; `uki` and `extra` are
  not required by the baseline.
- The conventional kernel is validated as an EFI PE kernel image. UKI/PE Addon
  section-profile validation is removed from current artifact publication.
- Inventory and GC track conventional Kernel and Initramfs artifact identities
  and references.
- Boot Manager compatibility must be tested for the exact `linux`/`initrd`
  profile and supported file formats.
- Secure Boot/authenticity for the separate initramfs remains unresolved and
  must be designed explicitly.
- The previous UKI architecture remains available as historical design material
  and is not an implementation commitment.

## Related documents

- [Boot Artifact Format](../specifications/boot-artifact-format.md)
- [BLS Entry Format](../specifications/bls-entry-format.md)
- [Storage Layout](../specifications/storage-layout.md)
- [Deferred UKI and PE Addon Boot
  Architecture](../proposals/uki-addon-boot-architecture.md)
- [ADR-004: Superseded UKI and PE Addon
  decision](adr-004-boot-artifact-architecture.md)
