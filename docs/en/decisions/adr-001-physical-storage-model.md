# ADR-001: Physical Storage Model {#adr-001}

- **Status:** Accepted
- **Date:** 2026-12-13
- **Decision owner:** Project owner

## Context

The system needs persistent management storage distinct from the final Composefs
root. Admin manages it offline or online; Bootup discovers the same resources
during early boot.

## Decision

The agreed top-level Physical Storage model contains:

~~~text
Physical Storage
├── boot/
├── state/
└── ostrya/
    └── repo/
~~~

The final operating-system root is assembled from a Composefs image. Runtime
/sysroot is a visibility/access convention for Physical Storage; it does not
imply a literal top-level sysroot directory on disk.

The current support scope is UEFI-only. Physical Storage's boot/ directory is
not automatically the ESP or UAPI $BOOT. The ESP and optional XBOOTLDR are
separate boot resources whose relationship to the layout must be specified
explicitly.

The storage design must not require Btrfs-only features; ext4 and Btrfs are
explicit compatibility targets.

## Alternatives considered

- Treat the OSTree physical root layout as the required on-disk layout.
- Make the final Composefs root the only management storage.
- Assume boot/ is always the ESP.

These were rejected because they conflate repository/runtime models or make
unsupported partition assumptions.

## Consequences

The complete path mapping, mount topology, ESP/XBOOTLDR discovery, metadata
placement, and filesystem durability protocol remain open. This ADR confirms the
top-level model only; it does not ratify every proposed path in the Storage
Layout specification.

## Related documents

- [Physical Storage and Sysroot](../architecture/physical-storage.md)
- [Storage Layout Specification](../specifications/storage-layout.md)
- [UAPI filesystem hierarchy
  reference](../references/uapi-filesystem-hierarchy.md)
