# Garbage Collection {#admin-garbage-collection}

## Purpose and ownership

Ostrya-admin owns system-level collection of States, Deployments, State-owned
configuration and persistent data, BLS entries, and boot artifacts. Ostrya owns
repository-object pruning according to its repository-level reachability model.
Admin must never delete Ostrya repository object files directly.

## Protection roots

GC preserves resources required by:

- the Deployment currently backing the running system;
- the Deployment selected for next boot;
- Deployments retained for rollback or explicitly pinned;
- active or recoverable administrative transactions;
- Bootup's active boot/resource-protection handoff;
- every required BootStore copy in a multi-disk installation;
- other Deployments sharing a Commit, Composefs image, Kernel Artifact, or
  Initramfs Artifact.

Current Booted identity is runtime evidence under `/run/ostrya/`. The State
registry and durable boot-success record describe historical outcomes; neither
is a substitute for current runtime evidence. Next-boot selection is a separate
Boot Manager integration fact.

## Authoritative boot inventory

For each Sysroot, XBOOTLDR contains `ostrya/<sysroot-uuid>/deployment.toml`.
This per-Sysroot inventory is the authoritative mapping from Deployment IDs to
BLS entry filenames and exact Kernel/Initramfs artifact references. GC validates
this inventory and the BLS entries it names. It does not scan BLS to discover
the authoritative Deployment set.

Unknown, unlisted, malformed, or foreign BLS entries are not automatically
garbage. They are reported for reconciliation and preserved unless ownership and
safe removal are positively established.

## Resource graph

The conceptual graph is:

- Sysroot → States;
- State → its `etc/`, `var/`, `.etc-work/`, `deployments.toml`, and Deployments;
- Deployment → `deploy.toml`, Commit, and per-Sysroot boot inventory record;
- boot inventory record → BLS entry, Kernel Artifact, and Initramfs Artifact;
- transaction/recovery record → staged and published resources;
- BootStore set → copies required for each boot path.

Commits and boot artifacts may be shared by multiple Deployments within their
permitted scope. A shared resource remains live while any protected reference
exists.

## Collection procedure

A safe conceptual collection pass:

1. Acquire the Sysroot and required BootStore coordination locks.
2. Load and validate the per-Sysroot boot inventory.
3. Resolve current Booted identity from runtime evidence and next-boot identity
   from the approved activation integration.
4. Load State registry outcomes, retained/pinned protections, transaction and
   recovery roots, and Bootup protection.
5. Validate every BLS entry named by the inventory.
6. For multi-disk BootStore sets, inspect every required store and compute the
   union of references.
7. Mark resources reachable from protected Deployments, States, and
   transactions.
8. Revalidate relevant inventory and protection state.
9. Remove only resources with proven ownership and no remaining reference.
10. Release Commit/image references through Ostrya's public API and request
    Ostrya repository GC only under its documented contract.
11. Reconcile and report the result.

The algorithm and internal reference bookkeeping remain implementation choices.
The protection invariants and component ownership are not optional.

## Safe removal ordering

Deployment removal must preserve State-owned `etc/` and `var/`; removing one
Deployment cannot delete data shared by the remaining Deployments in its State.
State removal is the operation that may remove those directories, and only after
all State and Deployment protections are cleared.

For boot resources, remove the owned BLS entry before removing its inventory
association. Artifacts remain protected by the inventory until that association
is removed. This ordering prefers a harmless orphaned artifact over a BLS entry
pointing to missing files after a crash.

## Multi-disk safety

A Sysroot bootable from multiple disks has a required BootStore set. GC computes
liveness from the union of inventory references across every required XBOOTLDR.
If a required store is unavailable, stale, or cannot be validated, GC fails
closed for affected resources. It must not infer that a Deployment is dead
because it is absent from only one copy.

This is a critical lesson from [bootc issue
#2653](https://github.com/bootc-dev/bootc/issues/2653), which documents data
loss when GC trusted a single stale ESP in a multi-disk root.

## Repository GC boundary

Admin makes Commit and Composefs image references visible to Ostrya through its
supported public retention/reference APIs. It does not implement a parallel
repository collector or parse repository internals. Exact API semantics must be
verified against the pinned Ostrya revision.

## Retention and reporting

The library must provide the established libostree-inspired management
capabilities for retaining and pinning Deployments, listing protected
Deployments, and cleaning up unprotected old Deployments. The default retention
count is configurable; the policy must never override Booted, next-boot, pinned,
transaction, or recovery protections.

A dry run reports candidate Deployments/artifacts, why each is eligible, the
roots retaining resources, foreign/orphan BLS entries, and unavailable
BootStores. A real report distinguishes Deployment removal, BLS removal,
artifact collection, repository pruning requested/completed, retained resources,
degraded BootStores, and recovery errors.

## References

- [GC Reference Model](../specifications/gc-reference-model.md)
- [Boot Storage Layout](../specifications/storage-layout.md)
- [Ostrya prune implementation at the pinned
  baseline](https://github.com/growler/ostrya/blob/43fe5f7960e47e66d665738fbd5e8c69dc701d0e/crates/ostrya/src/prune.rs)
- [libostree reference](../references/libostree.md)
- [bootc issue #2653: stale ESPs and
  GC](https://github.com/bootc-dev/bootc/issues/2653)
