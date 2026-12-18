# External References {#references-overview}

## Purpose and authority

This section records the external standards, upstream projects, and Linux
facilities that inform Ostrya. It is an evidence library, not a source of
project policy. Each reference distinguishes external requirements and observed
upstream behavior from stricter Ostrya choices.

Version-sensitive behavior identifies the reviewed version or commit. A review
date on a mutable upstream URL is not an immutable source pin.

## Standards

- [UAPI Linux File System Hierarchy](uapi-filesystem-hierarchy.md)
- [UAPI Boot Loader Specification](uapi-boot-loader-specification.md)
- [UAPI Discoverable Partitions Specification](uapi-discoverable-partitions.md)
- [UAPI Unified Kernel Image](uapi-uki.md) — external UKI/PE Addon standard
  reference retained for the deferred architecture.

## Upstream implementations and libraries

- [libostree](libostree.md) — Sysroot, locking, deployment, runtime identity,
  early boot, and cleanup concepts.
- [Ostrya Repository Library](ostrya-library.md) — repository ownership and
  public API research at the pinned Ostrya baseline.
- [bootc XBOOTLDR implementation](bootc-xbootldr.md) — Composefs/systemd-boot
  XBOOTLDR support and multi-disk GC failure lessons.
- [Visor Boot Manager](visor.md) — research on a possible future external Boot
  Manager; compatibility remains subject to conformance testing.

## Linux facilities

- [Composefs](composefs.md)
- [Linux OverlayFS](overlayfs.md)
- [Linux Early Boot and Root Transition](linux-boot-process.md)

## Evidence requirements

Every reference must state its last review date, version/revision where
available, exact source location, and claim boundary. Use primary sources and
pin implementation-specific behavior before relying on it in an implementation
contract.

A reference does not automatically make a feature mandatory for Ostrya. The
owning architecture or specification document must state the project decision
and explain any adaptation.
