# ADR-007: Mandatory Shared XBOOTLDR and Per-Sysroot Ownership {#adr-007}

- **Status:** Accepted
- **Date:** 2026-12-16
- **Decision owner:** Project owner

## Context

Ostrya needs a deterministic location for BLS Type #1 entries, Kernel Artifacts,
Initramfs Artifacts, and boot metadata. It must support more than one Linux
installation on a disk without overwriting another installation's boot resources
or allowing GC to delete resources still needed by another boot path. The design
must also support offline Deployment preparation.

## Decision

1. Ostrya supports UEFI only and requires an XBOOTLDR partition for every
   supported installation.
2. On GPT, XBOOTLDR is the UAPI `$BOOT` filesystem. The ESP remains separate for
   the external Boot Manager and is mounted at `/efi` when XBOOTLDR exists.
3. ESP and XBOOTLDR are shared by all operating systems installed on the same
   disk, following UAPI.1/UAPI.2. A disk has at most one partition of each type.
   Two Ostrya installations on one disk share those partitions.
4. Each Sysroot has a human-readable Sysroot ID and a stable Sysroot UUID. The
   UUID selects its namespace under `$BOOT/ostrya/<sysroot-uuid>/`.
5. The shared `$BOOT/loader/entries/` directory contains BLS Type #1 entries
   whose filenames include Sysroot UUID and Deployment ID.
6. Each Sysroot namespace contains `deployment.toml` (the authoritative
   per-Sysroot boot inventory) and its Kernel/Initramfs artifacts. Durable
   Deployment outcomes are stored in the owning State's `deployments.toml`.
7. The main Ostrya repository remains on that Sysroot's Physical Storage under
   `ostrya/repo/`; it is not placed on XBOOTLDR.
8. Physical Storage contains a real `boot/` mount-point directory. XBOOTLDR is
   mounted there, appears as `/sysroot/boot` during early boot, and remains
   visible as final `/boot`. Physical Storage remains accessible as runtime
   `/sysroot`.
9. Current Booted identity is runtime evidence under `/run/ostrya/`, published
   by Bootup after successful root transition. No persistent inventory stores an
   authoritative `booted = true` field.
10. Offline preparation may stage/build/cache boot artifacts under Physical
    Storage `ostrya/boot-staging/`; no boot files are written into the unmounted
    `boot/` mount-point directory.
11. Boot publication is transactional: artifacts are validated and published,
    then the inventory is updated, and the final BLS entry is published last.
12. GC uses the per-Sysroot inventory as its primary reference source, validates
    listed BLS entries, preserves unknown/foreign entries, and computes the
    union of references across all required BootStores for multi-disk roots.

## Alternatives considered

- One private ESP/XBOOTLDR pair per installed OS on the same disk.
- Use the ESP as `$BOOT` and leave XBOOTLDR optional.
- Place the primary Ostrya repository on XBOOTLDR.
- Discover all live Deployments by scanning BLS files.
- Write boot files directly into the unmounted Physical Storage `boot/`
  directory during offline preparation.

These alternatives were rejected because they conflict with UAPI's shared
per-disk boot partition model, make VFAT carry repository semantics it does not
provide, weaken GC ownership, or create hidden files under a future mount.

## Consequences

The design has a clear shared-disk ownership model and keeps the primary
repository on a native Physical Storage filesystem. It requires stable Sysroot
UUID lifecycle rules, a per-Sysroot inventory schema, cross-Sysroot BootStore
coordination, multi-disk synchronization, and careful VFAT durability testing.

The exact TOML schemas, lock primitive, artifact IDs, command-line grammar,
artifact authentication policy, and Boot Manager conformance remain separate
specification work.

## References

- [UAPI.1 Boot Loader
  Specification](../references/uapi-boot-loader-specification.md)
- [UAPI.2 Discoverable
  Partitions](../references/uapi-discoverable-partitions.md)
- [bootc XBOOTLDR implementation](../references/bootc-xbootldr.md)
- [Boot Storage Layout](../specifications/storage-layout.md)
- [GC Reference Model](../specifications/gc-reference-model.md)
