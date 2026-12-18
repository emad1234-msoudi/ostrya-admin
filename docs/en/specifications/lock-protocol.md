# Sysroot and BootStore Lock Protocol Specification {#lock-protocol-specification}

## Status and scope

**Status: Draft specification.** This document defines the required coordination
scopes for Sysroot mutation and shared XBOOTLDR publication. It does not select
the final Linux lock primitive or public Rust API.

Each OstryaAdmin instance manages one Sysroot. Several Sysroots may nevertheless
share one XBOOTLDR and its standard BLS directory.

## Required coordination scopes

The protocol distinguishes:

- **Sysroot scope:** State/Deployment lifecycle, metadata, activation, recovery,
  and GC for one installation.
- **BootStore scope:** publication/removal in a shared XBOOTLDR, especially
  changes to its shared `loader/entries/` directory and per-Sysroot namespaces.
- **Repository scope:** Ostrya-owned repository transactions and GC.

The implementation may use fewer or more physical locks, provided it preserves
these logical exclusion guarantees.

## Lock authority and placement

Sysroot coordination is cross-process; an in-process mutex alone is
insufficient. The BootStore coordination lock must serialize cooperating Admin
processes that mutate the same shared XBOOTLDR, including processes managing
different Sysroots on that disk.

The lock authority must not be a lock file stored on VFAT XBOOTLDR. The
architecture uses a host runtime lock coordinator (for example a stable file
under `/run/lock` keyed by validated BootStore identity) for the shared
BootStore lock. Sysroot locking is likewise held through a verified host
coordination mechanism associated with canonical Sysroot identity. Exact
primitive, path, and namespace behavior require implementation tests.

A lock file on VFAT is not assumed to provide reliable `flock`, POSIX locking,
or durable inode semantics.

## Acquisition order

When an operation affects both scopes, acquire locks in this order:

1. BootStore coordination lock(s), sorted by stable BootStore identity;
2. Sysroot lock(s), sorted by stable Sysroot UUID;
3. invoke Ostrya repository operations using Ostrya's own public transaction and
   locking API.

If implementation research demonstrates that a different order is required by
Ostrya's API, document and prove the revised order before implementation. Never
reach into Ostrya's private paths to acquire its lock.

## Critical sections

Sysroot-exclusive coordination is required for State/Deployment mutation,
activation, rollback selection, recovery, GC snapshot/reclamation, and changes
to runtime protection metadata.

BootStore-exclusive coordination is required for:
- publishing or replacing BLS entries;
- publishing or removing per-Sysroot boot inventory records;
- publishing or deleting conventional Kernel/Initramfs artifact files;
- synchronizing required multi-disk BootStore copies;
- boot-artifact GC and reconciliation.

Read-only operations may run concurrently only when they cannot observe partial
publication or race destructive mutation. Long build/fetch operations may occur
outside critical sections only after a durable transaction reservation protects
all staged resources from GC; publication reacquires the required locks and
revalidates the reservation.

## Bootup and GC protection

Bootup must establish protection for the selected Deployment and its required
resources before relying on them for root assembly. That protection must survive
the transition from initramfs into the running system. Current Booted identity
is then published under `/run/ostrya/` after successful root transition.

The exact lease/hand-off protocol, including failure and crash behavior, remains
a detailed implementation requirement. A historical success record is not a
substitute for a live protection lease.

## Repository lock ownership

Ostrya owns repository locking and transactions. Admin's Sysroot and BootStore
locks do not replace Ostrya's internal coordination. When an operation touches
both domains, Admin must use Ostrya's documented API and define a deadlock-free
boundary.

## Failure and recovery

The protocol must define timeout, cancellation, lock-owner crash, process
termination, stale transaction recovery, read-only storage, I/O errors, and
repeated recovery. Kernel-managed lock release does not make partially published
data safe; the durable transaction journal and inventory must be reconciled
before new destructive operations proceed.

## Reference

libostree documents an explicit Sysroot locking API because a Sysroot object is
not inherently safe against concurrent threads or external processes. This is
evidence for the coordination requirement, not a mandate to copy its lock
implementation: [libostree Sysroot
source](https://github.com/ostreedev/ostree/blob/main/src/libostree/ostree-sysroot.c).

## Open items

- Exact lock primitive and runtime lock path.
- Canonical identity and namespace behavior for BootStore lock names.
- Bootup lease lifetime and handoff across root transition.
- Timeout, cancellation, diagnostics, and recovery behavior.
- Filesystem and multi-process test matrix.
