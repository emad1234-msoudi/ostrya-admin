# State Management {#state-management}

## Purpose

A State is an independent operating-system installation context within a
Sysroot. It groups Deployments that share one persistent `var/` area and
provides a stable ownership boundary for Deployment lifecycle and persistent
data.

The concept is comparable to an OSTree stateroot, but the Ostrya State identity,
paths, metadata, and management APIs are project-defined.

## State invariants

- A State has one unique identity within its Sysroot.
- A State may exist with zero Deployments.
- A State owns exactly one persistent `var/` area.
- Every Deployment belongs to exactly one State.
- Deployments in the same State share that State's `var/`.
- Different States never share their `var/` areas.
- A Deployment does not own a separate independent `var/`.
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

The State's `var/` is persistent across Deployment switches within that State.
It is not copied when a new Deployment is created and is not garbage-collected
as if it were a per-Deployment cache.

The final mount and path mapping must comply with the Linux filesystem hierarchy
and the system image's directory policy. In particular, the mapping of `/var`,
`/home`, `/root`, and `/opt` must be explicit. This document does not assume
that every one of these paths is simply a child of the State's `var/` directory.

Ostrya-admin owns the lifecycle and protection of the State data. Ostrya-bootup
consumes and attaches the selected State's persistent data during root assembly.
Bootup does not create, delete, migrate, or garbage-collect States as an
administrative action.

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

A normal State removal includes all its Deployments and their private `etc/`
upper directories, plus State-owned metadata and persistent data. Shared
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

Primary reference: [OSTree deployment
model](https://github.com/ostreedev/ostree/blob/main/docs/deployment.md).

## Open questions

- What metadata identifies a State, and how is its identity encoded?
- Is State identity globally unique or unique only within one Sysroot?
- What is the exact binding between a State and the Ostrya repository?
- Which directory paths are physically stored under State `var/`, and which are
  mounted or symlinked?
- What are the consistency and recovery rules for State transfer?
- Does State removal require an explicit destructive confirmation token in the
  library API?
