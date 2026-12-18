# State Management {#state-management}

## Purpose

A State is an independent operating-system installation context within a
Sysroot. It groups Deployments and owns their shared persistent `var/` and
`etc/` data, OverlayFS workdir, and Deployment registry.

The concept is comparable to an OSTree stateroot, but the Ostrya State identity,
paths, metadata, and management APIs are project-defined.

## State invariants

- A State has one unique identity within its Sysroot.
- A State may exist with zero Deployments.
- A State owns exactly one persistent `var/` area and one persistent `etc/`
  upper.
- A State owns one `.etc-work/` directory and one `deployments.toml` registry.
- Every Deployment belongs to exactly one State.
- Deployments in the same State share that State's `var/` and `etc/`.
- Different States never share their `var/` or `etc/` areas.
- A Deployment does not own a separate `var/` or `etc/`.
- A State is associated with the installation's Ostrya repository; the exact
  repository binding format remains a specification topic.

## State lifecycle

The conceptual lifecycle is:

- **Create:** establish State identity, metadata, and its persistent data area.
- **Inspect:** enumerate Deployments and report State metadata and health.
- **Manage:** perform Deployment operations within the State.
- **Transfer:** move a State to another Storage context only when all required
  State data and its repository dependencies are transferred consistently.
- **Remove:** remove the State and all of its Deployments under explicit
  destructive-operation safeguards.

State creation must not require that a Deployment already exists. This allows an
installer or administrator to prepare a State before deploying its first system
image.

## Persistent var ownership

The State's `var/` and `etc/` are persistent across Deployment switches within
that State. Neither is copied when a new Deployment is created or collected as
if it were per-Deployment data. The State's `etc/` is the OverlayFS upper; the
selected image provides `/usr/etc` as lower, and `.etc-work/` is its workdir.
All Deployments in the State use the same upper. Rollback changes Root/Commit
only and preserves the current State `etc/` and `var/`.

The supported profile follows the OSTree-adapting FHS mapping: `/home` →
`/var/home`, `/root` → `/var/roothome`, `/opt` → `/var/opt`, `/srv` →
`/var/srv`, `/usr/local` → `/var/usrlocal`, and `/mnt` → `/var/mnt`. `/tmp` →
`/sysroot/tmp` is transient and outside State `var/`. The Commit's `/var`
directory is empty; the OS image's boot-time directory-population mechanism
creates target directories inside the owning State's `var/`. `/var/home` must be
a real State-local directory, not a symlink to global `/sysroot/home`. See
[Storage
Layout](../specifications/storage-layout.md#state-var-and-fhs-path-mapping).

Ostrya-admin owns the lifecycle and protection of the State data. Ostrya-bootup
consumes and attaches the selected State's persistent data during root assembly.
Bootup does not create, delete, migrate, or garbage-collect States as an
administrative action.

## Deployment registry

The State's `deployments.toml` is the persistent registry of its Deployment
members and durable boot outcomes. The high-level outcome facts are Prepared
(the Deployment is ready but has not yet completed a successful boot), Booted
successfully (it has crossed the Bootup success boundary at least once), and
Incomplete (an identifiable boot attempt did not reach that boundary). These
labels do not define a complete mutually exclusive state machine: for example, a
Deployment may have a prior successful boot and a later incomplete attempt. The
precedence and history representation remain open under OQ-035.

The historical Booted-successfully outcome does not mean that the Deployment is
running now. Current Booted identity is runtime evidence under `/run/ostrya/`,
published by Bootup after successful root transition. The registry must not
contain a mutable current `booted = true` assertion.

Ostrya-admin owns the architectural lifecycle of Deployment membership. Whether
Bootup writes outcome information directly or reports it to Ostrya-admin for
publication is not decided. The exact TOML schema, reader/validation semantics,
writer, versioning, and Admin/Bootup handoff remain open under OQ-035.

This State registry is distinct from the per-Sysroot XBOOTLDR `deployment.toml`
boot inventory, which maps Deployment IDs to BLS entries and boot-artifact
references for publication and GC.

## State removal

Removing a State is a destructive operation. It must be rejected or require an
explicitly authorized recovery path when:

- the State owns the currently booted Deployment;
- one of its Deployments is selected for the next boot;
- a Deployment is pinned or retained by policy;
- an in-progress transaction references State data;
- the State's `var/` is mounted or otherwise in active use;
- boot entries or boot artifacts still refer to Deployments in the State;
- a recovery procedure still requires the State.

A normal State removal includes its `var/`, `etc/`, `.etc-work/`,
`deployments.toml`, Deployment metadata, and Deployment directories. Shared
repository objects and boot artifacts must be removed only through their own
reference-aware lifecycle; they must not be blindly deleted with the State
directory.

The exact user confirmation and force-removal policy belongs to the public API
and recovery specifications.

## State transfer

The owner has identified State transfer to another Storage as a possible
capability, provided all required data and the repository are transferred. This
is not yet a complete migration contract.

A transfer design must define whether the operation is copy-based or move-based,
how open handles and mounted `var/` are handled, how repository references are
verified, how boot resources are recreated or relocated, and how the source
remains recoverable if the transfer is interrupted.

Cross-device transfer must not be described as an atomic rename. It requires a
staged copy, verification, publication, and explicit source-retirement
procedure.

## libostree comparison

OSTree stateroots group Deployments that share one `/var` directory. The
upstream deployment documentation describes that shared data model and explains
that the OS is responsible for managing data formats inside `/var`.

Ostrya adopts the State-scoped shared-`var` concept. It deliberately defines
independent State identity and its own storage contract; the exact OSTree path
`/ostree/deploy/$stateroot/var` is not prescribed for Ostrya.

See the [canonical libostree reference](../references/libostree.md) for the
upstream stateroot and shared-`var` model.

## Open questions

- What metadata identifies a State, and how is its identity encoded?
- Is State identity globally unique or unique only within one Sysroot?
- What is the exact binding between a State and the Ostrya repository?

- What are the consistency and recovery rules for State transfer?
- Does State removal require an explicit destructive confirmation token in the
  library API?
