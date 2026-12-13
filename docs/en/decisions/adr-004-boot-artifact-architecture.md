# ADR-004: Boot Artifact Architecture {#adr-004}

- **Status:** Accepted
- **Date:** 2026-12-13
- **Decision owner:** Project owner

## Context

The boot design needs independently managed kernel and initramfs artifacts,
while preserving the ability to associate a Deployment with the exact
artifacts it requires.

## Decision

The baseline architecture separates three layers:

1. Kernel Artifact Layer: independently stored UKI files.
2. Initramfs Artifact Layer: independently stored PE Addon files.
3. Deployment Boot Layer: a BLS Type #1 entry associating a Deployment
   with its Kernel UKI and Initramfs PE Addon.

The project profile uses the UAPI Type #1 uki key for the UKI and extra
for the PE Addon reference. The UKI contains .linux. The Addon does not
contain .linux and carries the .initrd payload required by the profile.
Multiple Deployments may share artifacts when full compatibility and
identity policy permits it.

## Alternatives considered

- Embed kernel and initramfs together in one non-modular UKI per Deployment.
- Use raw kernel plus conventional initrd BLS linux/initrd fields.
- Treat a PE Addon as a project-invented non-standard file.

The chosen model follows UAPI UKI and BLS facilities while keeping
artifact lifecycle separate from Deployment identity.

## Consequences

UAPI defines the format facilities, but the actual Boot Manager and EFI
stub must be tested together. The exact PE section allowlist, artifact
identity, signing, SBAT, PCR, command-line composition, and supported
consumer versions remain open. Visor compatibility is not established
by direct UKI launch alone.

## Related documents

- [Boot Artifact Format](../specifications/boot-artifact-format.md)
- [BLS Entry Format](../specifications/bls-entry-format.md)
- [UAPI BLS reference](../references/uapi-boot-loader-specification.md)
- [UAPI UKI reference](../references/uapi-uki.md)
