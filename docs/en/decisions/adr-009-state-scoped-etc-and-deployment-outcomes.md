# ADR-009: State-Scoped /etc and Durable Deployment Outcomes {#adr-009}

- **Status:** Accepted.
- **Date:** 2026-12-18.
- **Decision owner:** Project owner.

## Context

The former architecture stored an independent OverlayFS `etc/` upper in every
Deployment and copied it from a selected source Deployment when preparing the
next one. This made configuration lifecycle follow Deployment identity even
though the State already represented the persistent operating-system context
shared by its Deployments. The architecture also needs to distinguish durable
Deployment outcomes from the identity of the Deployment currently running.

## Decision

### State owns /etc

Each State owns exactly one persistent `etc/` upper directory, shared by every
Deployment in that State. The selected Composefs image supplies the
Deployment-specific `/usr/etc` lower layer. The State's `etc/` upper is used
with the State's `.etc-work/` directory for the active OverlayFS mount.

Creating a Deployment does not create, copy, or fork an `etc/` upper. The
previous source-Deployment copy workflow is superseded. Ostrya does not adopt
OSTree's three-way `/etc` merge.

A Deployment switch changes the immutable Root/Commit and therefore may change
the `/usr/etc` lower layer. It does not change the State's `etc/` upper or
`var/`. Rollback restores Root/Commit only; it does not roll back State
configuration or persistent user data.

### Durable Deployment outcomes

Each State has a `deployments.toml` registry for Deployment membership and
durable boot outcome. Its high-level outcome facts distinguish a prepared
Deployment that has not completed a successful boot, a Deployment that has
crossed the Bootup success boundary at least once, and an identifiable boot
attempt that did not reach that boundary. These facts are not yet a complete
mutually exclusive state machine: a prior successful boot and a later incomplete
attempt may both be relevant. The precedence and history representation remain
open under OQ-035.

This durable record is historical lifecycle information. It is not the
authoritative identity of the currently running Deployment. Bootup publishes
current Booted identity under `/run/ostrya/` after successful root transition.
No persistent `booted = true` field may replace runtime evidence.

The State registry and the per-Sysroot XBOOTLDR `deployment.toml` boot inventory
have distinct roles. The registry tracks State Deployment membership/outcome;
the XBOOTLDR inventory tracks BLS and boot-artifact references used by boot
publication and GC. The current model does not use a separate XBOOTLDR
`boot-success.toml` record; durable outcomes belong to the State registry.

## Consequences

- State storage contains `var/`, `etc/`, `.etc-work/`, `deployments.toml`, and
  the Deployment collection.
- The State's `etc/` upper and `.etc-work/` must be on the same filesystem.
- Bootup mounts the selected image's `/usr/etc` as lower and the owning State's
  `etc/` as upper.
- Deployment deletion never deletes State `etc/` or `var/`.
- State deletion removes its persistent data only after Deployment, runtime,
  mount, transaction, retention, and recovery protections are clear.
- The State registry is updated safely when Deployments are prepared, removed,
  or have a recorded boot outcome.
- Current Booted identity remains runtime data under `/run/ostrya/`.
- Existing documentation that assigns `etc/` to a Deployment or copies it during
  every Deployment creation is superseded.

## Alternatives considered

- Keep per-Deployment `etc/` uppers and copy from the latest Deployment.
- Perform OSTree-style three-way `/etc` merging.
- Share one mutable `/etc` across all States.

The accepted State-scoped model avoids repeated copying, preserves configuration
across Deployment switches and Rollback, and keeps independent States isolated.
A global `/etc` would violate State isolation.

## References

- [State and Deployment Model](../architecture/state-and-deployment-model.md)
- [State Management](../ostrya-admin/state-management.md)
- [Bootup etc and var preparation](../ostrya-bootup/etc-and-var.md)
- [Storage Layout Specification](../specifications/storage-layout.md)
- [libostree reference](../references/libostree.md)
- [Linux OverlayFS
  documentation](https://docs.kernel.org/filesystems/overlayfs.html)
