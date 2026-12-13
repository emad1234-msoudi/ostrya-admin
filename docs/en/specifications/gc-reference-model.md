# Garbage-Collection Reference Model Specification {#gc-reference-model-specification}

## Status and scope

**Status: Draft specification.** This document defines the protection and
reachability model required for safe cleanup of Deployments, States, boot
entries, boot artifacts, and repository content.

Ostrya-admin owns system-level lifecycle and reference coordination. Ostrya owns
the internal repository object model and repository-level garbage collection
mechanisms.

## Resource graph

The management layer must represent at least these relations:

- a State owns its `var/`, `.etc-work/`, and Deployments;
- a Deployment belongs to exactly one State;
- a Deployment references one Ostrya Commit;
- a Commit may resolve to a Composefs image commit and backing content through
  Ostrya;
- a Deployment references its private `etc/` upper;
- a Deployment boot association references a Kernel UKI and an Initramfs PE
  Addon;
- a BLS entry references the UKI and PE Addon paths required to boot its
  Deployment;
- multiple Deployments may share a Commit, UKI, or PE Addon.

The graph must preserve resource identity separately from path names. A path
that happens to exist is not proof that a resource remains live.

## Protection roots

Ordinary GC must protect resources reachable from every applicable root:

- the currently Booted Deployment;
- the Default Deployment selected for ordinary next boot;
- a Pending Deployment when the approved activation/test policy designates it as
  a protection root; the exact policy semantics remain unresolved;
- explicitly Pinned Deployments;
- Deployments retained by rollback or recovery policy;
- Deployments referenced by active or recoverable transactions;
- BLS entries that remain valid boot choices;
- boot artifacts referenced by protected Deployments or BLS entries;
- State resources required by any protected Deployment;
- resources held by an active boot or mount operation.

These roots are additive. A Deployment can be Booted and Pinned, Selected and
Retained, or protected for several independent reasons. Removing one protection
reason must not remove another.

## Reachability and deletion rules

A resource is eligible for reclamation only when no protection root reaches it
and no transaction or active mount can still use it.

A shared resource must remain while at least one live reference exists. This
applies to Commits, Composefs image commits/backing content, UKIs, and PE
Addons.

Deployment removal and content collection are separate operations:

1. remove a Deployment only after its own protection checks pass;
2. detach its administrative references and BLS association safely;
3. retain shared resources while any other reference remains;
4. collect unreferenced boot artifacts and repository content through their
   respective owners.

Ostrya-admin must not implement a second parser or collector for Ostrya
repository objects. It must invoke the supported Ostrya-level GC interface once
its exact API and reference semantics are verified.

## Boot entry and artifact safety

A UKI or PE Addon must not be deleted while any protected Deployment or retained
BLS entry references it.

If an entry is removed, deletion must be durably published before the referenced
artifact becomes eligible for collection. If the boot filesystem cannot provide
required atomicity or durability, the implementation must use a recoverable
journal/protocol.

An orphaned BLS entry is not automatically safe to delete: it may represent a
Deployment whose metadata is temporarily unavailable or an interrupted
transaction. Reconciliation must first classify the entry and its references.
Unknown entries not owned by Ostrya-admin must be preserved.

## State and etc workdir protection

A State cannot be removed while any Deployment or protected reference belongs to
it.

The State's `.etc-work/` must be protected while an OverlayFS mount uses it or
while a boot/administrative transaction may mount it. It must never be cleaned
as ordinary temporary data while an overlay is active. Stale-work recovery is a
dedicated, lock-coordinated action, not ordinary GC deletion.

The State's `var/` is persistent user/system data and must not be collected
merely because no current Deployment is booted from the State. State deletion
requires explicit administrative intent and full reference checks.

## Transaction and crash safety

GC must account for:

- transactions with staged resources but unpublished references;
- transactions that published some references but did not commit;
- interrupted BLS entry creation or removal;
- incomplete Deployment publication/removal;
- active mounts and bootup;
- stale or corrupt transaction records;
- shared repository and boot-artifact resources.

A crash must not turn an in-progress resource into an unreferenced resource
merely because its final reference has not yet been published. The transaction
protocol must expose a durable protection reference or recoverable journal state
before GC may reclaim it.

GC should be idempotent: repeating a completed or interrupted pass must converge
without deleting protected data.

## Ownership split

Ostrya-admin owns references between States, Deployments, BLS entries, and boot
artifacts. Ostrya owns references and reachability inside its repository,
including Commits, image commits, and repository objects. Cross-boundary
collection must coordinate without assuming that an Admin reference is
automatically visible to Ostrya.

The exact API used to pin or retain repository Commits during an administrative
transaction must be verified against the linked Ostrya revision. Do not invent a
ref name or GC API.

## Open items

- Canonical reference database/manifest and its on-disk representation.
- Exact protection semantics for Default and Pending.
- Retention and pinning policy.
- Transaction journal and crash reconciliation.
- Ostrya API for repository-level retention and GC.
- Boot artifact and BLS orphan reconciliation policy.
- Active mount/boot lease representation.
- State removal and `.etc-work` stale recovery protocol.
