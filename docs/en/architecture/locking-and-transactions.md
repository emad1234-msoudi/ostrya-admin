# Locking and Transactions {#locking-transactions}

## Safety requirement

Ostrya-admin must remain correct when multiple processes or threads attempt
to manage one Sysroot. An in-process mutex alone is insufficient. Conflicting
mutations require cross-process coordination.

## Lock domains

The design distinguishes:

1. **Sysroot mutation lock** for State, Deployment, activation, and GC
   changes.
2. **Ostrya repository coordination**, governed by Ostrya's own concurrency
   and locking contract. Ostrya-admin must not invent a lock protocol around
   Ostrya's internal files.
3. **Boot-artifact publication coordination** for shared UKI/Addon creation,
   reference updates, and cleanup.
4. **Read access**, concurrent only where the relevant metadata and
   repository APIs explicitly permit it.

The final design may combine compatible scopes but must define lock ordering
and avoid deadlocks.

## Lock contract

The implementation must specify lock location, primitive, ownership record,
acquisition and timeout behavior, release behavior, stale-lock handling,
and behavior when the same storage is mounted through multiple paths.

A recorded PID alone is not enough to declare a lock stale. PID reuse,
namespaces, host/target context, and process lifetime must be considered.

## Transaction contract

A transaction is a logical operation whose effects remain recoverable across
process termination, system crash, or power loss. The architecture does not
assume every multi-file operation can be made filesystem-atomic. It requires
partial operations to be detectable and safely completed, rolled back, or
retained for explicit recovery.

Every mutating workflow must define preconditions, reserved resources,
persistent intent/journal, ordered steps, publication/commit point,
durability barriers, retry/idempotency behavior, and recovery after
interruption.

## Staging and publication

New State, Deployment, metadata, and boot-entry content should be staged and
validated before publication. Atomic rename may publish content within one
filesystem when supported, but does not alone guarantee durability; files
and containing directories require the defined synchronization.

Physical Storage, ESP, XBOOTLDR, and repository data may be on separate
filesystems. No single rename commits changes across them. Such workflows
need durable intent and ordered recovery/reconciliation.

## Conceptual transaction states

| State | Meaning |
| ----- | ------- |
| Planned | Inputs and intended changes are recorded. |
| Prepared | Required resources have been staged or reserved. |
| Applying | Persistent changes are being published. |
| Committed | The operation's defined commit point is reached. |
| Cleanup pending | Committed, but temporary data remains. |
| Recovery required | Outcome cannot safely be inferred. |
| Aborted | Safely cancelled before commit. |

The journal schema and exact transition rules remain open.

## Operation boundaries

**Deployment preparation:** A Deployment is not published as prepared until
its required metadata, `etc/` upper, Commit/image references, and required
boot artifacts satisfy the preparation contract.

**Activation:** Changes the intended next-boot selection only. The currently
running root remains unchanged. The previous selection must remain recoverable
until the new selection is durably committed. BLS entry creation alone does
not establish default-selection semantics.

**Removal:** Proves the Deployment is not booted, selected, pinned, retained,
or transaction-referenced before detaching its own metadata and resources.

**GC:** Builds a protected live set, plans deletion, revalidates shared
references, and deletes in recoverable batches. See
[Garbage Collection](garbage-collection.md).

## Recovery

Mutable Sysroot open should detect outstanding transactions. It must not
silently perform broad repair. A dedicated recovery operation inspects the
journal and actual storage/repository state, then completes, rolls back, or
marks an operation for manual intervention.

Recovery must be idempotent. Unknown or corrupt journal versions cause safe
refusal. Uncertain resources are retained.

## Reference

See libostree's [OstreeSysroot API](https://ostreedev.github.io/ostree/ostree-OstreeSysroot.html)
and [Sysroot implementation](https://github.com/ostreedev/ostree/blob/main/src/libostree/ostree-sysroot.c)
for the Sysroot-scoped locking model. Ostrya must additionally coordinate
its independent boot-artifact and Composefs reference domains.

## Open decisions

- Lock primitive, path, timeout, and stale-lock protocol.
- Journal format and versioning.
- Commit points and fsync policy for each operation.
- Cross-filesystem recovery protocol.
- Recovery API and manual-intervention states.
