# Architecture Decision Records {#decision-index}

## Purpose

This directory records owner-confirmed decisions that constrain multiple
components or specifications. ADRs preserve context and alternatives; they do
not replace normative documents defining exact formats and runtime behavior.

An Accepted ADR means the architectural choice was explicitly confirmed by the
owner. It does not mean every implementation detail is settled or that the
architecture has been implemented.

## Accepted decisions

- [ADR-001: Physical Storage model](adr-001-physical-storage-model.md)
- [ADR-002: State and var model](adr-002-state-and-var-model.md)
- [ADR-003: Deployment identity](adr-003-deployment-identity.md)
- [ADR-004: Boot artifact architecture](adr-004-boot-artifact-architecture.md)
- [ADR-005: Bootloader independence](adr-005-bootloader-independence.md)
- [ADR-006: Deployment etc management](adr-006-etc-management.md)
- [ADR-007: Mandatory shared XBOOTLDR and per-Sysroot
  ownership](adr-007-xbootldr-architecture.md)

## Decision maintenance

When an accepted decision changes, create or update a superseding ADR and
preserve the old record as Superseded. Update affected architecture,
specification, and validation documents in the same reviewable change.
