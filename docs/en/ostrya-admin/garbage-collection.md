# Garbage Collection {#admin-garbage-collection}

## Purpose

Ostrya-admin owns system-level garbage collection of States, Deployments,
configuration upper directories, boot entries, and boot artifacts. Ostrya owns
repository-object pruning according to its repository-level reachability model.

These are coordinated but distinct collection domains. Admin must never bypass
Ostrya by manually deleting repository object files.

## Safety objective

GC must not remove any resource required by:

- the Deployment currently backing the running system;
- the Deployment selected for the next boot;
- retained rollback Deployments;
- explicitly pinned Deployments;
- active or recoverable administrative transactions;
- a boot or recovery path that the system is required to preserve;
- another protected Deployment that shares a Commit, Composefs image, UKI, or
  Addon.

The booted Deployment and the next-boot Deployment are separate protection
roots. Protecting only the next-boot selection is insufficient because the
running system may continue to depend on an older Deployment until reboot.

## Resource graph

GC must operate on an explicit reference graph, not a simple age-based directory
deletion rule.

The conceptual graph includes:

- Sysroot → State;
- State → Deployment inventory and State-owned `var/`;
- Deployment → Commit;
- Commit → Composefs image Commit or image attachment as represented by Ostrya;
- Deployment → private `etc/` upper;
- Deployment → Kernel UKI;
- Deployment → Initramfs PE Addon;
- Deployment → BLS entry;
- BLS entry → referenced UKI and Addon;
- transaction/recovery record → staged resources.

A Commit may be referenced by multiple Deployments. A UKI or Addon may be shared
by multiple Deployments. The graph must preserve these many-to-many
relationships.

## Root set

The GC root set must include at least:

- booted Deployment;
- next-boot Deployment;
- all retained Deployments;
- all pinned Deployments;
- Deployments protected by an explicit retention policy;
- Deployments referenced by active transactions;
- Deployments required by recovery records;
- artifacts referenced by protected Deployments or valid boot entries;
- resources temporarily reserved by an in-progress publication operation.

The exact representation of each root and how it is reconciled with external
boot state belongs in the GC Reference Model specification.

## Collection phases

A safe conceptual collection run is:

1. Acquire the required Sysroot/GC coordination lock.
2. Load and validate the current Sysroot inventory.
3. Resolve booted and next-boot identities.
4. Load retained, pinned, transaction, and recovery protections.
5. Build a consistent reference graph.
6. Mark all resources reachable from protected roots.
7. Identify unreferenced Deployments and artifacts eligible for deletion.
8. Revalidate that no new reference or protected state appeared.
9. Delete eligible Deployment-owned resources and metadata through transactional
   operations.
10. Release references to shared repository content and request Ostrya
    repository pruning only under the agreed repository coordination protocol.
11. Reconcile the graph and report the result.

This is a design outline, not a finalized algorithm. The implementation must
define locking, generation checks, temporary roots, and crash recovery to close
races.

## Concurrency and race prevention

A GC scan can become stale while another operation creates a Deployment,
publishes an artifact, or changes next-boot selection. A resource must be
protected before it becomes visible to a consumer.

The design must choose and specify a concurrency mechanism such as a global
exclusive lock, generation-based compare-and-swap, temporary transaction roots,
or a carefully defined combination. It must prevent the following unsafe
sequence:

1. GC observes an artifact as unreferenced.
2. Another operation publishes a Deployment that references the artifact.
3. GC deletes the artifact using its stale observation.

The same protection applies to repository content while a Deployment is being
prepared.

## Relationship with Ostrya pruning

Ostrya provides repository maintenance and pruning operations. At the identified
0.20.0 revision, its prune module describes a reachability walk rooted in
repository refs and commit relationships, with options controlling which refs
and history are roots.

That repository-level graph does not automatically include Ostrya-admin's State,
Deployment, BLS, UKI, Addon, or transaction references. Admin must ensure
required Commit and image references remain represented in a way Ostrya's prune
operation preserves, or use a documented API-level root/retention mechanism. The
exact integration must be verified before implementation.

Primary sources:
- [Ostrya prune implementation at the reference
  commit](https://github.com/growler/ostrya/blob/43fe5f7960e47e66d665738fbd5e8c69dc701d0e/crates/ostrya/src/prune.rs)
- [Ostrya crate API overview at the reference
  commit](https://github.com/growler/ostrya/blob/43fe5f7960e47e66d665738fbd5e8c69dc701d0e/crates/ostrya/README.md)
- [OSTree cleanup
  API](https://ostreedev.github.io/ostree/reference/ostree-Root-partition-mount-point.html)

## libostree comparison

libostree cleanup removes deployments and can coordinate repository pruning. Its
pinning API marks Deployments to avoid automatic GC, while deployment-writing
flags can retain current, pending, or rollback entries.

Ostrya adopts explicit retention and pinning concepts, but its collection graph
is wider because it includes Composefs image references, independent UKI and PE
Addon artifacts, BLS entries, and transaction/recovery roots. OSTree's
deployment count policy must not be copied without adapting it to these resource
classes.

## Reporting and dry run

The library should provide a non-destructive collection plan that reports
candidate Deployments and artifacts, the reason each is eligible, and any
resource retained due to a protection reference. A dry run must not mutate
metadata or repository refs.

A real GC report should distinguish deleted Deployment data, deleted unshared
artifacts, repository pruning requested/completed, skipped resources, and errors
requiring recovery.

## Open questions

- What exact graph schema and root categories are normative?
- How does Admin make Commit and Composefs image content visible as roots to
  Ostrya pruning?
- Which lock/generation strategy prevents races with activation and publication?
- Is retention count-based, policy-based, explicit pinning, or a combination?
- What is the ordering of Deployment deletion, BLS removal, artifact
  dereference, and repository prune?
- How are interrupted GC runs resumed safely?
