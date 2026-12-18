# Deployment Management {#deployment-management}

## Purpose

A Deployment is an independently identified prepared system instance belonging
to one State and referencing one Ostrya Commit. It is the unit selected by the
boot chain and resolved by Ostrya-bootup.

A Commit and a Deployment are distinct identities. Multiple Deployments may
reference one Commit. Each Deployment has its own `deploy.toml` metadata and
boot-artifact association, but it does not own private `etc/` or `var/`
directories; those belong to its State.

## Deployment invariants

- Every Deployment belongs to exactly one State.
- Every Deployment has a unique ID within the defined Sysroot identity scope.
- Every Deployment references a valid Commit in the installation's Ostrya
  repository.
- Multiple Deployments may reference one Commit.
- Each Deployment has a `deploy.toml` metadata file.
- The State's `deployments.toml` records the Deployment and its durable boot
  outcome.
- The currently Booted status is runtime state, not a mutable assertion in
  `deploy.toml` or `deployments.toml`.
- A Deployment is not eligible for activation until its required content and
  boot resources are complete and validated.
- A prepared Deployment may remain unselected for next boot.

## Identity and metadata

The Deployment ID is its lifecycle identity; the Commit checksum is only a
content reference. `deploy.toml` stores the Deployment identity, State
binding, Commit reference, OS identity derived from the Commit, kernel metadata
needed for boot compatibility, and other stable fields required by the
metadata specification.

The State-level `deployments.toml` registry stores the collection and durable
outcome of its Deployments. The two files have different responsibilities:
`deploy.toml` describes one Deployment; `deployments.toml` indexes the
State's Deployments and records whether each is ready-but-not-yet-booted,
successfully booted, or left incomplete by a failed/incomplete boot attempt.

Neither file is authoritative for current Booted identity. Bootup publishes
runtime identity under `/run/ostrya/` after successful root transition.

## Preparation

Preparation creates a Deployment from a validated Commit and associates its
required boot resources. Its conceptual responsibilities are:

1. Validate the target Sysroot and State.
2. Resolve and validate the target Commit through Ostrya APIs.
3. Allocate a unique Deployment ID.
4. Stage and validate `deploy.toml` and the State registry update.
5. Associate and validate the required conventional Kernel and Initramfs
   artifacts.
6. Validate the Commit/Composefs image relationship through Ostrya.
7. Publish the Deployment and its registry record as one recoverable
   administrative operation.
8. Mark the Deployment ready for later activation without changing the
   next-boot selection.

The exact transaction implementation and publication mechanics are not
prescribed here. An incomplete Deployment must never become eligible for
activation.

Preparation does not create, copy, or modify the State's `etc/` upper. It does
not create a per-Deployment `var/`. All Deployments in the State use the same
State-owned mutable areas when booted.

## Durable outcome and runtime status

The State registry has three durable outcomes: prepared/ready but not yet
successfully booted; successfully booted and used; and boot attempt failed or
incomplete. These outcomes support management, recovery, and retention. They
are not intended to form a large internal finite-state machine.

The currently Booted Deployment is identified only through Bootup's runtime
evidence under `/run/ostrya/`. The selected next-boot Deployment is separately
obtained from the supported Boot Manager integration. These facts can coexist
with a durable successful-boot outcome for an older Deployment.

## Deletion

Deleting a Deployment must be refused while it is currently Booted, selected
for next boot without a safe replacement, pinned, retained by policy, referenced
by an in-progress transaction, or required for recovery.

Deletion coordinates its `deploy.toml`, State registry entry, BLS entry,
Kernel/Initramfs references, Commit/image references, and any transaction
records. It does not delete the State's `etc/` or `var/`, because those are
shared by the remaining Deployments in that State. Shared repository objects
are released only through Ostrya's public reference/GC APIs.

## Ordering and libostree relationship

The library exposes deterministic Deployment enumeration and distinct
Booted/next-boot/retained/pinned facts. Directory order is not a boot-priority
contract. Ostrya adopts libostree's distinction between a Commit and an
installed Deployment and its separate runtime Booted identity, while using
independent Deployment IDs and a Composefs root.

See [Activation and rollback](activation-and-rollback.md) and the
[libostree reference](../references/libostree.md).
