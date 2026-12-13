# Locking and Transactions {#locking-and-transactions}

## Purpose

Locking and transactions protect a Sysroot against conflicting administrative
operations, concurrent processes, and interruption during multi-step changes.

Ostrya-admin must support online and offline management without allowing two
actors to corrupt the same installation state. The library is responsible for
system-level coordination; repository-internal locking remains the
responsibility of Ostrya.

## Concurrency domains

The implementation must distinguish at least:

- concurrent calls within one OstryaAdmin instance;
- multiple OstryaAdmin instances in one process targeting the same Sysroot;
- independent processes targeting the same Sysroot;
- Admin operations overlapping with boot-time reads by Ostrya-bootup;
- Admin operations overlapping with repository operations performed through
  Ostrya;
- garbage collection overlapping with Deployment creation, activation, artifact
  publication, or removal.

A per-object mutex alone is insufficient because it cannot coordinate
independent processes or distinct handles to the same installation.

## Lock scope

The architectural requirement is Sysroot-scoped coordination. The final lock
protocol must define the lock resource, ownership identity, exclusive/shared
modes if any, acquisition order, timeout and cancellation behavior, stale-lock
behavior, and crash release semantics.

The design should avoid holding a global exclusive lock across long network
transfers where doing so would unnecessarily block unrelated inspection or
maintenance. If a workflow releases a lock during a long operation, it must
reserve the resources it is constructing through a transaction record or
equivalent protection mechanism before releasing the lock.

## Lock hierarchy

The detailed protocol must define a global acquisition order for locks covering:

- Sysroot administrative metadata;
- State or Deployment mutation;
- boot-entry and boot-artifact storage;
- Ostrya repository transactions and maintenance.

Deadlock avoidance must be explicit. A callback invoked while holding a
repository lock must not recursively call repository operations that wait for
the same lock.

Ostrya's repository library has its own transaction and lock model. Ostrya-admin
must not bypass it by directly modifying repository internals.

## Transaction model

A transaction is a logical administrative operation that may involve several
filesystem and repository actions. It must define:

- operation identity;
- target Sysroot and affected resources;
- staged outputs;
- publication point;
- commit or abort state;
- durable progress sufficient for recovery;
- references that protect staged resources from GC;
- cleanup rules for abandoned work.

A transaction must not be considered committed merely because one directory or
metadata file was written. The success boundary is the point at which all
required resources are durable, validated, and published according to that
operation's contract.

## Conceptual transaction states

| State             | Meaning                                                       |
| ----------------- | ------------------------------------------------------------- |
| Planned           | Inputs and intended changes are recorded.                     |
| Prepared          | Required resources have been staged or reserved.              |
| Applying          | Persistent changes are being published.                       |
| Committed         | The operation's defined commit point has been reached.        |
| Cleanup pending   | The operation is committed, but temporary data remains.       |
| Recovery required | The outcome cannot safely be inferred without reconciliation. |
| Aborted           | The operation was safely cancelled before its commit point.   |

These are explanatory states, not a finalized journal schema or persistent enum.
The exact transitions and recovery rules belong to the transaction
specification.

## Publication and durability

Persistent mutations should use staged construction followed by atomic
publication where the filesystem supports the required operation. The
implementation specification must state the exact synchronization protocol,
including when file and directory metadata are synchronized and how supported
filesystems provide the required guarantees.

A rename may provide atomic namespace visibility on a filesystem, but it must
not be treated as a complete power-loss durability guarantee without the
required sync ordering.

The implementation must not assume Btrfs snapshots or subvolumes. ext4 and Btrfs
are explicit compatibility targets.

## Cancellation and process termination

Before the publication point, cancellation should abort the operation and leave
only recoverable staging data. After publication begins, the operation must
either finish the critical sequence or leave a durable recovery record that
makes the outcome unambiguous.

Process termination releases kernel-managed file locks where applicable, but it
does not automatically clean staged directories or undo already published files.
Recovery must reconcile persistent transaction state.

## Online versus offline locking

Online and offline contexts share the same Sysroot-level coordination protocol.
Online mode additionally protects resources used by the running system and may
require mount namespace isolation for safe writes.

A process must not assume that opening the Sysroot grants exclusive access.
Every mutation must follow the lock protocol, and read operations that depend on
a consistent snapshot must specify whether they require a shared lock or a
stable generation.

## libostree comparison

The libostree Sysroot API explicitly states that the object is not inherently
safe for concurrent use by threads or external processes and provides
`ostree_sysroot_lock()`, `try_lock()`, and unlock operations. This is an
important precedent for making concurrency an explicit contract rather than an
incidental implementation detail.

Ostrya adopts Sysroot-scoped locking as a requirement. The exact lock primitive
and transaction journal are project-specific. Ostrya repository transactions
must be used for repository writes and must not be conflated with Admin's
multi-resource transaction.

Primary references:
- [OstreeSysroot
  API](https://ostreedev.github.io/ostree/reference/ostree-Root-partition-mount-point.html)
- [libostree Sysroot
  implementation](https://github.com/ostreedev/ostree/blob/main/src/libostree/ostree-sysroot.c)
- [Ostrya repository transaction
  API](https://github.com/growler/ostrya/blob/43fe5f7960e47e66d665738fbd5e8c69dc701d0e/crates/ostrya/README.md)

## Open questions

- Which Linux locking primitive is selected for cross-process coordination?
- Are shared locks required for status and inventory operations?
- What is the transaction journal format and recovery state machine?
- How are temporary GC roots registered and released?
- What lock ordering is required between Admin and Ostrya repository operations?
- How is Bootup protected from Admin mutations while it is resolving and
  mounting a Deployment?
