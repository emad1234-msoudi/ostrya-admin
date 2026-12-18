# Garbage-Collection Reference Model Specification {#gc-reference-model-specification}

## Status and scope

**Status: Draft specification.** This document defines the cross-component
reference model for States, Deployments, boot inventory, BLS entries, boot
artifacts, transactions, and repository content.

Ostrya-admin owns system-level references and lifecycle. Ostrya owns the
repository's internal object graph and repository-level collection.

## Authoritative inventory

Each Sysroot has a stable UUID namespace on XBOOTLDR:
`$BOOT/ostrya/<sysroot-uuid>/`. Its `deployment.toml` is the authoritative
per-Sysroot boot inventory. It maps Deployment IDs to exact BLS filenames,
Kernel Artifact IDs/paths and Initramfs Artifact IDs/paths, and required
identity and integrity metadata.

GC MUST load and validate this inventory as its primary source of boot
references. It MUST NOT enumerate BLS entries to discover the live Deployment
set. BLS files named by the inventory are checked for existence and agreement;
they are not the source of truth.

Unlisted, unknown, malformed, or foreign BLS files are preserved and reported.
They may be removed only after a separate reconciliation operation proves
ownership and safe disposition. The inventory itself must be integrity-checked
against its Sysroot UUID and schema version.

## Resource graph

The graph includes:
- Sysroot → State;
- State → its single `etc/`, `var/`, `.etc-work/`, `deployments.toml`, and
  Deployments;
- Deployment → Commit and per-Deployment `deploy.toml`;
- Deployment → inventory record;
- inventory record → BLS entry, Kernel Artifact, and Initramfs Artifact;
- transaction/recovery record → staged and published resources;
- Booted runtime evidence → currently running Deployment;
- BootStore set → all copies required for boot redundancy.

A Commit or artifact may have multiple Deployment references within its
permitted sharing scope. A shared resource remains live while any protected
reference exists.

## Protection roots

Ordinary GC protects:
- the currently Booted Deployment, identified from runtime evidence under
  `/run/ostrya/`;
- the next-boot Deployment, determined through the approved Boot Manager
  integration;
- retained rollback and explicitly Pinned Deployments;
- resources required by active/recoverable transactions;
- resources held by Bootup's early-boot protection lease;
- artifacts referenced by protected inventory records;
- every required BootStore copy for a multi-disk bootable Sysroot.

The durable `boot-success.toml` is historical evidence of the last successful
root transition. It is not proof of the currently Booted Deployment and is not a
substitute for runtime protection.

## Reachability and deletion

A resource is eligible only when no protection root or transaction references it
and its ownership is proven. Deployment removal, BLS removal, artifact
collection, and repository pruning are distinct operations.

For a Deployment removal:
1. record a recoverable removal transaction;
2. remove the owned BLS entry;
3. remove that Deployment's association from the inventory;
4. collect artifacts only after no inventory or transaction references remain;
5. release Commit/image references through Ostrya's public API;
6. request repository GC only after the retention contract is satisfied.

This ordering ensures a crash cannot leave a BLS entry pointing to resources
already reclaimed. A crash after BLS deletion but before inventory update may
leak resources temporarily, which is the safe outcome.

## Multi-disk BootStore sets

When a Sysroot is bootable from multiple disks, the required BootStore set
contains every ESP/XBOOTLDR pair needed for independent boot. GC computes the
union of references across every required XBOOTLDR. If one required store is
unavailable, stale, or cannot be validated, GC must fail closed for affected
resources. It must not infer global liveness from one store.

This requirement addresses the failure documented by [bootc issue
#2653](https://github.com/bootc-dev/bootc/issues/2653), where a single stale ESP
was trusted as the full liveness set.

## State protection

A State cannot be removed while it owns a protected Deployment. Its `etc/` and
`var/` contain persistent configuration and data and are not removed merely
because no Deployment is currently booted from that State. Its `.etc-work/` is
protected while an OverlayFS mount or recovery transaction may use it.
Deployment removal must never delete the shared State `etc/` or `var/`.

## Repository ownership

Admin references to Commits and Composefs images must be made visible to
Ostrya's public retention/GC API. Admin must not parse or delete Ostrya
repository objects itself. Exact API semantics must be verified against the
pinned Ostrya revision.

## Open items

- Exact `deployment.toml` schema and integrity policy.
- Default/Pending/one-shot selection and next-boot reference authority.
- Bootup lease and runtime evidence format/handoff.
- Transaction journal schema and crash reconciliation.
- Ostrya public API for Commit/image retention and pruning.
- Required BootStore set discovery and synchronization.
