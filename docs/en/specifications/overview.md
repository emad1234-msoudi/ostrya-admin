# Cross-Component Specifications {#specifications-overview}

## Purpose and authority

This section defines the precise contracts shared by Ostrya-admin,
Ostrya-bootup, and the storage/boot environment. It turns system architecture
into formats, identities, layouts, and behavioral invariants.

A specification is normative only where statements are explicitly identified as
approved project requirements or verified external requirements. Draft schema
details and unresolved behavior remain marked TBD.

## Document map

- [Storage Layout](storage-layout.md) defines Physical Storage, mandatory
  XBOOTLDR, shared-disk ownership, per-Sysroot namespaces, offline staging,
  publication, and multi-disk handling.
- [Deployment Metadata Format](deploy-toml.md) defines each Deployment's
  `deploy.toml` on Physical Storage.
- [State and Deployment Identity](deployment-identity.md) distinguishes State,
  Deployment, Sysroot, and Commit identities.
- [Boot Artifact Format](boot-artifact-format.md) defines the current
  conventional Kernel and Initramfs artifact profile.
- [BLS Type #1 Entry Format](bls-entry-format.md) defines the shared
  `$BOOT/loader/entries/` profile.
- [Admin/Bootup Contract](admin-bootup-contract.md) specifies the handoff from
  administrative preparation to early-boot consumption.
- [GC Reference Model](gc-reference-model.md) defines the authoritative
  per-Sysroot boot inventory and cross-component protection roots.
- [Sysroot and BootStore Lock Protocol](lock-protocol.md) defines coordination
  for Sysroot mutation and shared XBOOTLDR publication.

The former UKI + PE Addon design is retained separately as a [deferred
historical proposal](../proposals/uki-addon-boot-architecture.md); it is not
part of the current baseline and is not planned for current development.

## How the specifications fit together

Storage Layout defines where persistent resources live and how the mandatory
shared boot filesystem relates to each Physical Storage Sysroot. Deployment
identity and `deploy.toml` define each Deployment. The per-Sysroot XBOOTLDR
`deployment.toml` inventory maps those Deployments to BLS entries and boot
artifacts. The owning State's `deployments.toml` records Deployment membership
and durable boot outcomes, while current Booted identity lives under
`/run/ostrya/`.

Boot Artifact Format and BLS Entry Format define the conventional files and
their boot-entry references. Admin/Bootup Contract defines the handoff. GC
Reference Model and Lock Protocol protect those resources across concurrent
operations, crashes, and multi-disk boot paths.

Component documents explain workflows; this section owns exact shared contracts
and should not duplicate external standards research.
