# ADR-005: External Bootloader Independence {#adr-005}

- **Status:** Accepted
- **Date:** 2026-12-13
- **Decision owner:** Project owner

## Context

The project must manage bootable Deployments without taking ownership of the
external UEFI Boot Manager installation or its private configuration.

## Decision

Installing, building, updating, replacing, patching, or internally configuring
the external Boot Manager is outside Ostrya-admin and Ostrya-bootup scope.

Ostrya-admin owns management of project BLS Type #1 entries and associated
Kernel/Initramfs artifact lifecycle. This does not grant authority over Boot Manager
binaries, private configuration, or firmware NVRAM BootOrder. A compatible
external Boot Manager consumes the published project contract.

Visor is a possible future candidate, not a currently selected or mandatory
dependency. A candidate is compatible only after its actual behavior passes
profile tests.

## Alternatives considered

- Have Admin install and configure one specific Boot Manager.
- Have Admin generate vendor-private configuration as a fallback.
- Delegate all BLS and artifact lifecycle to the Boot Manager.

These were rejected because they blur ownership and undermine the intended
bootloader-independent architecture.

## Consequences

Next-boot selection and one-time boot integration require a documented,
non-private interface. BLS entry creation alone is not proof that an entry is
selected. Compatibility must be tested by Boot Manager version.

## Related documents

- [System boundaries](../architecture/system-boundaries.md)
- [Activation and rollback](../ostrya-admin/activation-and-rollback.md)
- [BLS Entry Format](../specifications/bls-entry-format.md)
- [Visor reference](../references/visor.md)
