# Sysroot Lock Protocol Specification {#lock-protocol-specification}

## Status and scope

**Status: Draft specification.** This document defines lock scopes, safety
invariants, and coordination requirements for concurrent Ostrya-admin,
Ostrya-bootup, and GC activity. It does not select a specific Linux lock
primitive or public Rust API.

Each OstryaAdmin instance manages one Sysroot. Multiple processes or instances
may still attempt to access the same Physical Storage, so the library must
provide cross-process coordination rather than relying only on in-process
mutexes.

## Required lock scopes

The protocol must coordinate these logical scopes:

- **Sysroot scope** — operations that publish or remove system-wide management
  state, change next-boot selection, or alter shared references.
- **State scope** — State lifecycle, State var ownership, and the State-level
  `.etc-work/`.
- **Deployment scope** — Deployment metadata, private etc upper, lifecycle
  state, and removal.
- **Boot namespace scope** — BLS entries and shared UKI/PE Addon references on
  the boot filesystem.
- **Repository scope** — Ostrya repository transactions and GC, owned and locked
  by Ostrya rather than reimplemented by Ostrya-admin.

The final implementation may use fewer physical locks, including one
Sysroot-wide lock, provided all required exclusion and visibility properties are
met.

## Shared and exclusive behavior

The protocol must distinguish read-only inspection from mutation.

Read operations may proceed concurrently only when they cannot observe a
partially published transaction or race with destructive mutation. Operations
that create, update, activate, remove, recover, or collect resources require
exclusive protection over every affected logical scope.

A lock must be associated with canonical Sysroot identity, not only a
process-local object address or caller-provided path string. Two path aliases to
the same Sysroot must not bypass mutual exclusion.

## Critical sections

The following operations require coordinated exclusive protection:

- State creation/removal;
- Deployment creation, publication, activation, and removal;
- changes to Default/Pending selection;
- BLS entry creation, replacement, and deletion;
- boot artifact publication and collection;
- GC reference-graph snapshot and reclamation;
- repair/recovery of interrupted transactions;
- mutation or cleanup of a State's `.etc-work/`.

An operation that changes multiple resource classes must protect the whole
logical transaction, not lock each file independently and expose a partially
updated state.

## OverlayFS workdir exclusion

A State's `.etc-work/` is reserved for the active `/etc` overlay of that State.
The lock protocol must prevent a second overlay mount from using the same
workdir concurrently, including mounts initiated by offline administration or
recovery tools.

The selected Deployment's etc upper and the State workdir must be on the same
filesystem. A lock does not make a cross-filesystem layout valid.

No process may clear, replace, or repurpose `.etc-work/` while its overlay mount
is active. Stale-work recovery must first establish that no active mount or
transaction owns it.

## Bootup and GC coordination

Bootup must establish protection for the selected Deployment and its required
resources before relying on them for root assembly. GC must not remove the
selected Deployment, its Commit/image references, State data, etc upper, or
required boot artifacts during that interval.

The mechanism may be a Sysroot read/boot lease, durable boot-attempt record, or
another verified design. The exact primitive, lifetime, handoff across root
transition, and crash behavior remain TBD.

After successful root transition, runtime Booted detection must protect the
running Deployment even if the early-boot lease is released.

## Repository lock ownership

Ostrya owns repository-level locking and transactions. Ostrya-admin must not
assume that an Admin Sysroot lock replaces repository synchronization. When an
administrative operation needs both Sysroot metadata and repository state,
integration must define a deadlock-free acquisition order and transaction
boundary.

The exact Ostrya lock API and lock ordering must be checked against the pinned
Ostrya version before implementation. Do not hold a repository lock by reaching
into private repository paths.

## Failure, interruption, and recovery

The protocol must define behavior when a lock is held, timeout and cancellation,
stale-lock detection where applicable, process crash and reboot semantics,
ownership diagnostics, recovery of abandoned transactions, prevention of GC
while a transaction is recoverable, and behavior when Physical Storage becomes
read-only or reports I/O errors.

A process crash may release kernel-managed locks, but lock release alone does
not make partially published data safe. Recovery must reconcile transaction
state before new mutations or GC proceed.

## Implementation choice deliberately open

The project has not selected `flock`, POSIX record locks, OFD locks, a Rust lock
crate, or a custom lease/journal design. The selected mechanism must be tested
for the actual supported filesystems and for offline/online use.

libostree's Sysroot documentation states that a Sysroot object is not by default
safe against concurrent threads or external processes and documents an explicit
locking API. This is evidence for the need for an external coordination
boundary, not a requirement to copy libostree's lock implementation.

Reference: [libostree
ostree-sysroot.c](https://github.com/ostreedev/ostree/blob/main/src/libostree/ostree-sysroot.c).

## Open items

- Physical lock primitive and lock-file/lease location.
- Lock hierarchy and exact acquisition order.
- Sysroot identity and alias resolution.
- Bootup lease lifetime and post-switch-root handoff.
- Timeout, cancellation, and diagnostics.
- Transaction journal and stale-owner recovery.
- Filesystem-specific lock behavior and test matrix.
