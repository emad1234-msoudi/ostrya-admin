# ADR-001: Physical Storage Model {#adr-001}

- **Status:** Accepted; boot-filesystem details superseded by ADR-007
- **Date:** 2026-12-13
- **Decision owner:** Project owner

## Context

The system needs persistent management storage distinct from the final Composefs
root. Admin manages it offline or online; Bootup discovers the same resources
during early boot.

## Decision

The agreed top-level Physical Storage model is:

~~~text
Physical Storage
├── boot/
├── state/
└── ostrya/
    └── repo/
~~~

The final operating-system root is assembled from a Composefs image. Runtime
`/sysroot` is the access path to the real Physical Storage filesystem; it does
not imply a literal top-level `sysroot/` directory on disk.

The project is UEFI-only and targets ext4 and Btrfs without requiring
Btrfs-specific correctness features. Ostrya owns repository internals under
`ostrya/repo/`.

## Boot-filesystem clarification

This ADR originally left the ESP/XBOOTLDR relationship open. That part of the
decision is superseded by [ADR-007](adr-007-xbootldr-architecture.md): XBOOTLDR
is mandatory, shared per GPT disk, mounted at Physical Storage `boot/`, and used
as UAPI `$BOOT`. The ESP remains separate for the external Boot Manager.

The earlier uncertainty must not be used to describe XBOOTLDR as optional in the
Ostrya supported profile.

## Alternatives considered

- Treat the OSTree physical-root layout as the required on-disk layout.
- Make the final Composefs root the only management storage.
- Assume Physical Storage `boot/` is always the ESP.

These were rejected because they conflate repository/runtime models or make
unsupported partition assumptions.

## Consequences

The top-level Physical Storage model is fixed. Exact State/Deployment path
grammar, metadata schemas, mount propagation, filesystem durability, and storage
migration remain specified in their owning documents.

## Related documents

- [Physical Storage and Sysroot](../architecture/physical-storage.md)
- [Storage Layout Specification](../specifications/storage-layout.md)
- [ADR-007: Mandatory Shared XBOOTLDR](adr-007-xbootldr-architecture.md)
