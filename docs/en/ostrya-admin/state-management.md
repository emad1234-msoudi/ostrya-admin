# State Management {#state-management}

## Purpose and ownership

A State is an independent operating-system installation context within one
Sysroot. It groups Deployments that share the same persistent system data and
configuration. The concept is comparable to an OSTree stateroot, while Ostrya's
identities, paths, metadata, and management contracts are project-defined.

A State owns exactly:

- one `var/`, shared by every Deployment in the State;
- one `etc/` OverlayFS upper, shared by every Deployment in the State;
- one `.etc-work/`, reserved for the active `/etc` overlay;
- one `deployments.toml` registry describing its Deployment records and durable
  boot outcomes;
- its Deployment collection, with per-Deployment `deploy.toml` metadata.

Different States never share these mutable areas. A State may exist before its
first Deployment.

## State lifecycle

Ostrya-admin creates, inspects, manages, transfers when supported, and removes
States. Bootup consumes an existing State and attaches its persistent data; it
does not create, delete, migrate, or collect States.

State creation establishes its identity and State-owned directories. The
initialization policy must create a valid empty `etc/` upper and `var/` area,
and a suitable OverlayFS work directory. The precise creation mechanics remain
implementation-defined within the storage and OverlayFS contracts.

## Persistent configuration and var

The State's `etc/` is the persistent upper layer for the merged runtime
`/etc`. The selected Deployment's Composefs image supplies `/usr/etc` as
lowerdir; all Deployments in the State share the same upper. Deployment
creation never copies `etc/`, and rollback never restores an older `etc/`.
The State's `.etc-work/` is used only by the active overlay and must meet
OverlayFS same-filesystem and exclusive-use requirements.

The State's `var/` is persistent across Deployment switches. It is not copied
from a Commit during ordinary upgrades, and a Deployment does not have a
separate `var/`. The Commit must contain an empty `/var`; the OS initializes
runtime directories using its normal mechanisms. The complete persistent path
mapping, including `/home`, `/root`, `/opt`, `/srv`, `/usr/local`,
`/mnt`, and `/tmp`, is defined by the
[State and Deployment Model](../architecture/state-and-deployment-model.md).

## Deployment outcome registry

The State's `deployments.toml` is the durable registry for the State's
Deployments. It records the durable outcome of each Deployment:

- prepared and registered, but not yet successfully booted;
- booted and successfully used, based on a completed boot/root transition;
- boot attempt failed or did not complete, leaving an incomplete outcome.

These are the durable outcomes requested by the project; they are not an
elaborate internal state machine. The exact TOML schema, field names, and
reconciliation mechanics remain in the metadata specification.

Current Booted identity is different: Bootup publishes it under
`/run/ostrya/` after successful root transition, and Admin reads that runtime
evidence. The durable registry and historical boot result must not be used as
proof that a Deployment is currently running.

## State removal

Removing a State is destructive. It must be rejected or require an explicit
recovery path when the State owns the currently Booted Deployment, a Deployment
is selected for next boot, any Deployment is pinned or retained, a transaction
or recovery operation references the State, or its `etc/`, `var/`, or
`.etc-work/` is mounted or in active use.

State removal includes its registry, Deployment metadata, State-owned
configuration, persistent data, and State-local resources. Shared repository
objects and boot artifacts are removed only through their own reference-aware
lifecycle; they must not be blindly deleted with the State directory.

## State transfer

State transfer is a possible capability, not a finalized migration contract. A
future transfer must preserve the identity/data relationship among `etc/`,
`var/`, Deployments, repository references, and boot resources. Cross-device
transfer requires staged copying, verification, publication, and source
retirement; it is not an atomic rename.

## libostree comparison

OSTree stateroots group Deployments that share one `/var`. Ostrya adopts this
State-scoped sharing principle and extends the same ownership boundary to
mutable `/etc`. Unlike OSTree, Ostrya does not keep a private `/etc` per
Deployment or perform a three-way merge. See the
[libostree reference](../references/libostree.md) for the versioned comparison.

## Open questions

- Exact State identity encoding and path grammar.
- Exact `deployments.toml` schema and compatibility policy.
- State-to-repository binding representation.
- State transfer protocol and interrupted-transfer recovery.
- Public API confirmation requirements for destructive State removal.
