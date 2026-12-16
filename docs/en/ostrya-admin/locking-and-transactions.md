# Locking and Transactions {#locking-and-transactions}

## Purpose

Ostrya-admin coordinates concurrent management of one Sysroot and publication to
a shared per-disk XBOOTLDR. Transactions make multi-resource operations
recoverable after process termination, I/O errors, or power loss. Ostrya
repository locking and transactions remain owned by Ostrya.

## Coordination domains

The implementation must coordinate:
- threads and Admin instances targeting one Sysroot;
- independent processes targeting one Sysroot;
- distinct Sysroots that share one XBOOTLDR;
- Admin publication/removal overlapping with Bootup reads;
- GC overlapping with Deployment creation, activation, artifact publication, or
  removal;
- Admin operations that also use Ostrya repository APIs.

A per-object mutex is insufficient. Sysroot and shared BootStore coordination
are separate logical scopes. The BootStore lock is needed because distinct
Sysroots share the standard BLS directory and filesystem metadata.

## Locking contract

The Sysroot lock protects one installation's metadata and lifecycle. The
BootStore lock serializes changes to one shared XBOOTLDR across all
installations using it. The lock authority is a host runtime coordinator, not a
lock file on VFAT. Exact primitive and paths remain implementation choices.

When both are needed, acquire BootStore locks in stable identity order, then
Sysroot locks in Sysroot UUID order, then use Ostrya's own repository API. See
[Sysroot and BootStore Lock Protocol](../specifications/lock-protocol.md).

## Transaction model

Every multi-resource operation records:
- transaction identity and operation type;
- target Sysroot and required BootStore set;
- affected Deployments and resources;
- staged output locations and expected digests;
- publication order and commit point;
- durable progress and recovery decision;
- temporary GC protections;
- cleanup/abort behavior.

The durable Admin transaction journal and build cache live on Physical Storage
under `ostrya/boot-staging/`, so they remain available when XBOOTLDR is
detached. The published per-Sysroot boot inventory and success history live on
XBOOTLDR.

## Boot publication transaction

The boot publication sequence is defined in [Storage
Layout](../specifications/storage-layout.md). Its key ordering is:

1. reserve the transaction and stage/build/sign artifacts locally;
2. acquire the required BootStore and Sysroot locks;
3. validate the actual XBOOTLDR mount and identity;
4. copy artifacts to temporary files on XBOOTLDR and verify them there;
5. publish final artifact names;
6. publish the per-Sysroot inventory;
7. publish the BLS entry filename last;
8. commit the journal and release locks.

A cross-filesystem rename from Physical Storage to XBOOTLDR is not assumed
atomic. BLS publication is the externally visible bootability commit point.

## Transaction states

The following conceptual states are useful for recovery, but are not yet a
frozen persistent enum:

| State             | Meaning                                             |
| ----------------- | --------------------------------------------------- |
| Planned           | Inputs, targets, and intended changes are recorded. |
| Prepared          | Required resources are staged or reserved.          |
| Applying          | Persistent resources are being published.           |
| Committed         | The operation's commit point has been reached.      |
| Cleanup pending   | Committed; temporary resources remain.              |
| Recovery required | Persistent state needs reconciliation.              |
| Aborted           | Safely cancelled before the commit point.           |

The journal schema, state transitions, and exact fsync protocol remain TBD.

## Removal and GC

Removal uses a recoverable journal. Remove an owned BLS entry before dropping
its inventory association; the inventory then continues protecting artifacts if
a crash occurs between those steps. Delete artifacts only after all inventory,
transaction, runtime, and multi-disk references are gone.

GC must hold the relevant coordination locks or use an equivalent generation
protocol that prevents a stale scan from deleting a newly referenced resource.

## Durability and filesystem behavior

Do not assume rename alone guarantees power-loss durability. The implementation
must test file and directory synchronization, temporary-file replacement, VFAT
behavior, and crash recovery on the supported boot filesystem. The main Physical
Storage targets ext4 and Btrfs without Btrfs-only correctness dependencies.

## Ostrya integration

Ostrya owns repository-level transactions and locks. Admin must use public
Ostrya APIs and must not bypass them by manipulating repository internals. The
exact lock interaction must be checked against the pinned Ostrya version.

## Open items

- Transaction journal schema and crash-point matrix.
- Exact lock primitive, path, and timeout policy.
- Bootup lease handoff into runtime protection.
- VFAT synchronization/rename guarantees and test results.
- Ostrya repository lock and retention API integration.
