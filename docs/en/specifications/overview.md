# Cross-Component Specifications {#specifications-overview}

## Purpose and authority

This section defines the precise contracts shared by Ostrya-admin,
Ostrya-bootup, and the storage and boot environment. It turns the system
architecture into formats, identities, layouts, and behavioral invariants.

A specification is normative only where its statements are explicitly
identified as approved project requirements or verified external requirements.
A draft field, unresolved schema detail, or proposed behavior must not be
treated as a finalized ABI.

## Document map

- [Storage Layout](storage-layout.md) defines the conceptual on-disk
  organization and the relationships among Physical Storage, State,
  Deployment, boot resources, and repository data.
- [Deployment Metadata Format](deploy-toml.md) defines the proposed
  deploy.toml record and identifies unresolved schema details.
- [State and Deployment Identity](deployment-identity.md) distinguishes
  State IDs, Deployment IDs, and Commit checksums.
- [Boot Artifact Format](boot-artifact-format.md) describes the project
  metadata associated with Kernel UKIs and Initramfs PE Addons.
- [BLS Type #1 Entry Format](bls-entry-format.md) defines the project's
  Boot Loader Specification entry profile.
- [Admin/Bootup Contract](admin-bootup-contract.md) specifies the handoff
  between administrative preparation and early-boot consumption.
- [GC Reference Model](gc-reference-model.md) defines the cross-component
  resource-reference contract used to protect live and retained resources.
- [Sysroot Lock Protocol](lock-protocol.md) defines coordination requirements
  for operations that share a Sysroot.

## How the specifications fit together

Storage Layout establishes where managed resources belong. Identity and
deploy.toml define how States and Deployments are identified and described.
Boot Artifact Format and BLS Type #1 Entry Format describe the boot resources
associated with a Deployment. Admin/Bootup Contract connects the prepared
installation to the boot-time consumer. GC Reference Model and Sysroot Lock
Protocol protect those resources across concurrent operations and lifecycle
changes.

The component documents explain why and when these contracts are used.
This section owns the exact shared rules; it should not duplicate component
workflows or external standards research.
