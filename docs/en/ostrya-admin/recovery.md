# Administrative Recovery {#administrative-recovery}

## Purpose

Recovery restores a consistent, inspectable Sysroot after an administrative
operation fails or is interrupted. It covers incomplete Deployment creation,
partial activation, interrupted deletion, boot-artifact publication, and garbage
collection.

Recovery is owned by Ostrya-admin for persistent administrative state.
Ostrya-bootup owns boot-time failure handling and root-assembly errors. The
shared contract must allow Admin to inspect the outcome of the most recent boot
attempt without taking over Bootup's responsibility.

## Recovery principles

- Recovery must be explicit, idempotent where possible, and safe to repeat.
- Recovery must not delete a resource whose reference status is uncertain.
- Recovery must preserve the booted Deployment and a valid next-boot path.
- Recovery must distinguish incomplete work from a committed operation.
- Recovery must not invent a replacement Deployment or silently change the
  selected boot target.
- Repository objects must be reconciled through Ostrya APIs, not direct
  filesystem deletion.
- Unknown metadata versions or corrupt transaction records must fail
  conservatively.

## Recoverable operation classes

The recovery design must cover interruption during:

- Sysroot initialization;
- State creation or removal;
- Commit acquisition and verification;
- Deployment staging and metadata publication;
- updating or recovering the State-scoped `etc/` upper and its registry;
- conventional Kernel and Initramfs artifact generation and validation;
- BLS entry creation, replacement, or removal;
- next-boot activation;
- Deployment deletion;
- State transfer;
- GC graph construction and collection;
- Ostrya repository pruning coordinated with Admin references.

## Transaction records

Every multi-resource operation that cannot be represented by one atomic
filesystem operation needs durable progress information. The final transaction
specification must define the record schema, transaction ID, operation kind,
affected resource IDs, current phase, publication state, and recovery action.

A transaction record must be written and synchronized before exposing resources
that GC or another operation could otherwise misclassify as unreachable.

The transaction record is not a substitute for validating the actual filesystem
state. Recovery must compare the journal with the resources it describes and
tolerate crashes between a filesystem mutation and journal update.

## Recovery procedure

The conceptual recovery process is:

1. Open and lock the Sysroot.
2. Load the transaction and recovery inventory.
3. Validate booted and next-boot Deployment identities.
4. Identify incomplete or contradictory operations.
5. Classify each operation as safely resumable, safely abortable, already
   committed, or requiring operator intervention.
6. Preserve all resources needed by booted, next-boot, retained, pinned, and
   recovery-protected Deployments.
7. Resume or roll back only according to a deterministic operation-specific
   rule.
8. Rebuild derived inventories and reference data.
9. Record the recovery result and release temporary protections only after
   reconciliation.

Recovery must not run destructive cleanup as a side effect of merely opening a
Sysroot.

## Bootup interaction

Ostrya-bootup reports whether the selected Deployment could be resolved and
whether root assembly and root transition completed. Admin consumes that result
to determine the booted Deployment and protect its resources.

Bootup failure must not cause Admin to assume that the next-boot Deployment
became the booted Deployment. The previous valid Deployment and the failed
candidate must remain distinguishable.

The exact communication and persistence channel belongs to the Admin/Bootup
contract and Package 3.

## libostree comparison

libostree's Sysroot and deployment operations include explicit load, write,
cleanup, and deployment-state mechanisms, and its implementation uses temporary
files and atomic replacement for some boot metadata updates. Those techniques
are useful references but are not a complete transaction protocol for Ostrya.

Ostrya-admin must define recovery across Deployment metadata, State `etc/`
upper, registry data, BLS entries, Kernel/Initramfs artifacts, Composefs
references, and repository roots. The separate Bootup process introduces an
additional handoff that OSTree's internal model does not define for this
project.

Primary references:
- [libostree Sysroot
  implementation](https://github.com/ostreedev/ostree/blob/main/src/libostree/ostree-sysroot.c)
- [libostree Deployment
  implementation](https://github.com/ostreedev/ostree/blob/main/src/libostree/ostree-sysroot-deploy.c)
- [OSTree deployment
  documentation](https://github.com/ostreedev/ostree/blob/main/docs/deployment.md)

## Open questions

- What durable transaction journal format is used?
- Which operations can be resumed, and which must be rolled back?
- How are corrupt or unknown-version transaction records handled?
- What is the recovery behavior when booted identity cannot be established?
- How is Bootup's last boot result made available to offline Admin after a
  failed boot?
- What operator intervention interface is expected from library consumers?
