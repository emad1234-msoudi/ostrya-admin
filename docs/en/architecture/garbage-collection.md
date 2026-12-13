# Garbage Collection and Resource Protection {#garbage-collection}

## Purpose

GC is a reference-aware administrative operation, not blind directory
cleanup. Ostrya-admin may remove data only after proving it is unreachable
from every protected root and is not reserved by an active operation.

## Resource domains

The collector coordinates State and Deployment metadata, per-Deployment
`etc/` upper directories, Ostrya Commits and repository objects,
Composefs image content, Kernel UKIs, Initramfs PE Addons, UAPI BLS entries,
and temporary transaction/staging data.

Repository object reclamation must use Ostrya's supported GC and object
lifecycle APIs. Ostrya-admin must not directly delete internal Ostrya object
paths.

## Protected roots

At minimum, the live set includes:

1. The currently booted Deployment.
2. The Deployment selected for the next boot.
3. Explicitly pinned Deployments.
4. Deployments retained for rollback or recovery.
5. Deployments referenced by active or incomplete transactions.
6. Deployments required by an explicit fallback/recovery policy.
7. Valid boot entries intentionally retained.
8. UKIs and Addons referenced by protected Deployments or entries.
9. Commits, Composefs images, and repository objects required by them.
10. Resources reserved by an active Ostrya operation.

If protection cannot be determined reliably, GC fails closed.

## Reference graph

```text
Protected Deployment
  ├── deploy.toml and metadata
  ├── private etc/ upper
  ├── State
  │   └── shared var/
  ├── Ostrya Commit
  │   └── Composefs image and repository objects
  ├── Kernel UKI
  ├── Initramfs PE Addon
  └── UAPI BLS entry
```

Deployments may share Commits, UKIs, and Addons. Shared resources are
collectible only when no protected Deployment, retained entry, transaction,
or other authoritative reference requires them.

## Collection phases

A safe GC operation should:

1. Acquire Sysroot and artifact-publication coordination.
2. Inspect active transactions and temporary references.
3. Discover booted, selected, pinned, retained, and policy-protected roots.
4. Build the live reference graph.
5. Validate references and reject ambiguity or corruption.
6. Produce a dry-run plan explaining each candidate.
7. Revalidate critical references immediately before deletion.
8. Delete in safe, recoverable batches.
9. Delegate repository-object collection to Ostrya.
10. Persist the result and any pending cleanup.

A dry run must not mutate the Sysroot.

## Booted and next-boot protection

The booted Deployment is never removed by ordinary GC. Its metadata,
private `etc/`, State relationship, Commit/image, required repository
objects, UKI, Addon, and required boot-entry representation remain protected.

The next-boot Deployment is protected independently. This is essential when
an upgrade has been activated but the system has not rebooted.

If booted identity is unknown or contradictory, GC refuses destructive
collection. If next-boot selection cannot be established, all plausible
selected candidates remain protected until reconciliation.

## Artifact sharing

Reference counts may optimize collection but are not the sole authority
unless updates are transactional and independently verifiable. Liveness must
be reconstructible from authoritative Deployment metadata, entry
associations, and transaction records.

Payload hashes alone do not prove UKI or Addon interchangeability. The
artifact identity and compatibility policy governs sharing.

## Concurrency and recovery

GC must coordinate with creation, activation, removal, artifact publication,
and Ostrya's repository concurrency contract. It must not delete based on a
stale live-set snapshot while another process creates a reference.

Interrupted GC is recoverable. Uncertain resources are retained. Deletion
must detach owning references before reclaiming shared resources.

## State removal

A State's `var/` is persistent data shared by its Deployments. Removing a
State requires explicit intent and proof that no protected Deployment
belongs to it. Ordinary GC must not delete an empty State's data merely
because it currently has no Deployment.

## libostree references

See [ostree-admin-cleanup](https://ostree.readthedocs.io/en/latest/man/ostree-admin-cleanup.html),
[ostree-admin-pin](https://ostree.readthedocs.io/en/latest/man/ostree-admin-pin.html),
and [OSTree deployment documentation](https://github.com/ostreedev/ostree/blob/main/docs/deployment.md).
Ostrya extends the behavioral model with Composefs objects and independent
boot-artifact references.

## Open decisions

- Authoritative source of every reference edge.
- Reconstructed graph versus persistent reference counts.
- Default retention and pin policy.
- Selection-source reconciliation.
- Artifact metadata and GC schema.
- Cross-filesystem deletion/recovery ordering.
- Ostrya repository GC API and coordination.
