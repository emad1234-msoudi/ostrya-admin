# Garbage Collection {#admin-garbage-collection}

## Purpose and ownership

Ostrya-admin owns system-level collection of States, Deployments, configuration
uppers, BLS entries, and boot artifacts. Ostrya owns repository-object pruning
according to its repository-level reachability model. Admin must never delete
Ostrya repository object files directly.

## Protection roots

GC must preserve every resource required by:
- the Deployment currently backing the running system;
- the Deployment selected for next boot;
- retained rollback and explicitly pinned Deployments;
- active or recoverable administrative transactions;
- Bootup's active boot/resource-protection lease;
- required BootStore copies in a multi-disk installation;
- another Deployment sharing a Commit, Composefs image, Kernel Artifact, or
  Initramfs Artifact.

The Booted Deployment and next-boot Deployment are separate roots. Current
Booted identity is runtime evidence under `/run/ostrya/`, not a mutable field in
persistent Deployment metadata.

## Authoritative boot inventory

For each Sysroot, XBOOTLDR contains `ostrya/<sysroot-uuid>/deployment.toml`.
This per-Sysroot inventory is the primary authoritative mapping from Deployment
IDs to BLS entry filenames and exact Kernel Artifact/Initramfs Artifact
references.

GC MUST load and validate this inventory before inspecting BLS. It MUST NOT scan
BLS files to discover the authoritative Deployment set. For every inventory
association, GC validates that the expected BLS entry exists and agrees with the
recorded Deployment and artifact identities. BLS is a consistency check and
boot-interface artifact, not the primary liveness database.

Unknown, unlisted, malformed, or foreign BLS entries are not automatically
garbage. They are reported for reconciliation and preserved unless ownership and
safe removal are positively established. A Sysroot may never delete another
Sysroot UUID namespace.

## Resource graph

The conceptual graph includes:
- Sysroot → State;
- State → its single `var/`, `etc/`, `.etc-work/`, `deployments.toml`, and
  Deployments;
- Deployment → Commit and its `deploy.toml` metadata;
- Deployment → per-Sysroot inventory record;
- inventory record → BLS entry, Kernel Artifact, and Initramfs Artifact;
- transaction/recovery record → staged and published resources;
- BootStore set → copies required for each boot path.

Commits and artifacts may be shared by multiple Deployments within their defined
sharing scope. A resource remains live while any protected reference exists.

## Collection procedure

A safe conceptual pass is:

1. Acquire the Sysroot lock and required BootStore coordination lock.
2. Load and validate the per-Sysroot inventory and its generation.
3. Resolve current Booted identity from runtime evidence and next-boot identity
   from the approved activation integration.
4. Load retained, pinned, transaction, recovery, and Bootup lease protections.
5. Validate every BLS entry named by the inventory.
6. For multi-disk BootStore sets, inspect every required store and compute the
   union of references.
7. Mark all resources reachable from protected Deployments and transactions.
8. Revalidate inventory generation and protection state.
9. Remove only resources with proven ownership and no remaining reference.
10. Release repository references and invoke Ostrya's supported GC API; never
    manipulate repository internals.
11. Reconcile and report results.

The exact algorithm, generation protocol, and Ostrya retention/GC API must be
specified and verified before implementation.

## Safe removal ordering

For a Deployment being removed, record a recoverable removal transaction, remove
its owned BLS entry first, and only then remove its inventory association. The
inventory therefore continues protecting its artifacts if a crash occurs after
BLS deletion. Artifacts become GC candidates only after the inventory
association is removed and no other protection remains.

This ordering prefers an orphaned artifact (space leak) over a visible BLS entry
whose referenced artifacts or Deployment have been deleted.

## Multi-disk safety

A Sysroot bootable from multiple disks has a required BootStore set. GC must
compute liveness from the union of inventory references across every required
XBOOTLDR. If a required store is unavailable, stale, or cannot be validated, GC
must fail closed for affected resources. It must not infer that a Deployment is
dead because it is absent from only one copy.

This is a critical lesson from [bootc issue
#2653](https://github.com/bootc-dev/bootc/issues/2653), which documents data
loss when GC trusted a single stale ESP in a multi-disk root.

## Repository GC boundary

Ostrya's repository-level graph does not automatically include Admin's State,
Deployment, BLS, artifact, and transaction references. Admin must preserve
Commit/image references through verified Ostrya public APIs or documented refs
before requesting repository pruning. The exact mechanism must be confirmed
against the pinned Ostrya revision. Admin must not implement a parallel
repository collector.

## Dry run and reporting

A dry run reports candidate Deployments/artifacts, the exact reason each is
eligible, the roots that retain resources, foreign/orphan BLS entries, and
unavailable BootStores. It does not mutate metadata or repository refs.

A real report distinguishes Deployment removal, BLS removal, artifact
collection, repository pruning requested/completed, retained resources, degraded
BootStores, and recovery errors.

## References

- [GC Reference Model](../specifications/gc-reference-model.md)
- [Boot Storage Layout](../specifications/storage-layout.md)
- [Ostrya prune implementation at the pinned
  baseline](https://github.com/growler/ostrya/blob/43fe5f7960e47e66d665738fbd5e8c69dc701d0e/crates/ostrya/src/prune.rs)
- [bootc issue #2653: stale ESPs and
  GC](https://github.com/bootc-dev/bootc/issues/2653)
