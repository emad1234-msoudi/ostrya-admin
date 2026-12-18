# State and Deployment Model {#state-deployment-model}

## State

A State is an independent operating-system installation context within a
Sysroot, conceptually comparable to an OSTree stateroot. The State is the
persistent-data and configuration boundary shared by its Deployments.

A State:

- has its own identity and metadata;
- contains zero or more independently identified Deployments;
- owns exactly one persistent `var/` area shared by all its Deployments;
- owns exactly one persistent `etc/` OverlayFS upper shared by all its
  Deployments;
- owns one `.etc-work/` directory for the active `/etc` OverlayFS mount;
- shares none of these State-owned mutable areas with another State.

A State may exist before its first Deployment. Removing it is destructive and
must preserve the protection and recovery rules defined by the Admin lifecycle
and GC contracts.

## Deployment identity and metadata

A Deployment is an independently identified prepared system instance belonging
to exactly one State and referencing one Ostrya Commit. Multiple Deployments may
reference the same Commit; a Commit checksum is not a Deployment identifier.

Each Deployment has a `deploy.toml` metadata file containing its identity, State
binding, Commit reference, OS identity and the other stable information required
by the metadata specification. It must not claim that the Deployment is
currently booted.

The State-level `deployments.toml` registry records the Deployment collection
and its durable management outcome. It distinguishes a registered, ready
Deployment that has not yet booted successfully; a Deployment with a recorded
successful boot; and a Deployment whose boot attempt failed or did not complete.
The precise schema and field names are specified separately. This registry is
not the source of current runtime identity.

## State-scoped /etc

**Confirmed project decision:** `/etc` mutable configuration belongs to the
State, not to an individual Deployment.

The State owns one `etc/` upper directory. For a selected Deployment, the lower
configuration tree is that Deployment image's `/usr/etc`. Ostrya-bootup
assembles the merged `/etc` view with OverlayFS:

- lowerdir: `/usr/etc` from the selected Deployment's Composefs image;
- upperdir: the owning State's `etc/`;
- workdir: the owning State's `.etc-work/`.

All Deployments in the same State therefore see the same persistent upper
configuration, while their immutable lower defaults may differ by Commit.

Creating a Deployment does not copy, clone, merge, or otherwise initialize a
private `etc/` upper. There is no Deployment-to-Deployment `/etc` copy step and
no OSTree three-way merge. The State's existing `etc/` remains in place when the
selected Commit changes.

This has an intentional consequence: rollback changes the immutable Root/Commit
and its `/usr/etc` lower layer, but does not roll back State-owned `/etc`
changes. Configuration changes made while using a newer Deployment remain
visible after selecting an older Deployment in the same State.

The `etc/` upper and `.etc-work/` must satisfy OverlayFS requirements, including
same-filesystem placement and exclusive use of the work directory by the active
overlay. Their lifecycle and failure handling are defined in the Bootup and
storage specifications.

## State-scoped persistent data and FHS paths

The State's `var/` is persistent and shared across its Deployments. It is not
copied from each Commit on upgrade and is not per-Deployment. The system image
must provide an empty `/var` in the Commit; first-boot directory initialization
belongs to the operating system's normal mechanisms (for example tmpfiles).

Ostrya adopts the OSTree-style persistent-path mapping documented in the
filesystem-layout reference:

| Image path   | Persistent target                                                      |
| ------------ | ---------------------------------------------------------------------- |
| `/home`      | `/var/home`                                                            |
| `/opt`       | `/var/opt`                                                             |
| `/srv`       | `/var/srv`                                                             |
| `/root`      | `/var/roothome`                                                        |
| `/usr/local` | `/var/usrlocal`                                                        |
| `/mnt`       | `/var/mnt`                                                             |
| `/tmp`       | `/sysroot/tmp` (special physical-Sysroot mapping; not under State var) |

The listed image paths are symbolic links to their persistent targets, with the
exception of `/tmp`, whose target is the Physical Storage `tmp/` area exposed
through `/sysroot`. The State `var/` itself is attached as the runtime `/var`.
The Commit's `/var` must be empty; the symlink targets are created when the
persistent State data is initialized.

This mapping is an explicit Ostrya profile based on the upstream OSTree
recommendations, not a claim that FHS itself mandates these symlinks. An OS
profile may document additional supported paths, but it must not silently
redirect or remove paths outside this contract.

## Creation, activation, rollback, and removal

Deployment preparation creates a new Deployment record and prepares its
immutable-content and boot-resource associations. It does not create another
State `etc/` or copy the existing one. Preparation is distinct from explicit
next-boot activation.

Switching Deployments requires reboot; the running root is not replaced in
place. Rollback selects a previously retained Deployment for a later boot.
Because `etc/` and `var/` are State-owned, rollback changes the selected
immutable Root/Commit while preserving both State-owned mutable areas.

A Deployment must not be removed while it is booted, selected for next boot,
retained or pinned, required by an in-progress operation, or needed for
recovery. Removing a Deployment does not remove State `etc/` or `var/`. State
removal owns deletion of those areas, subject to the State-level protection
rules.

## Relationship to libostree

Ostrya adopts the libostree stateroot principle that Deployments in one
installation context share one persistent `/var`, and the documented
OSTree-style persistent path mapping. Ostrya deliberately does **not** adopt
OSTree's per-Deployment `/etc` and three-way merge model. Instead, the
persistent `etc/` upper belongs to the State and is shared by its Deployments.

See [libostree and filesystem-layout references](../references/libostree.md) for
upstream evidence and the exact mapping boundary.
