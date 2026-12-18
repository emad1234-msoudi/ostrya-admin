# ADR-009: State-scoped /etc {#adr-009}

- **Status:** Accepted
- **Date:** 2026-12-18
- **Decision owner:** Project owner

## Context

The previous architecture stored an independent OverlayFS `etc/` upper in
every Deployment and copied it from a selected source Deployment during
preparation. This required a configuration-copy operation, complicated the
lifecycle and made rollback restore an older configuration upper together with
the old immutable system.

The State already defines the sharing boundary for persistent data: all
Deployments in one State share one `var/`, while separate States remain
isolated. Mutable system configuration belongs to the same installation
context and should follow that boundary.

## Decision

Each State owns exactly one persistent `etc/` upper directory. Every
Deployment in that State uses the same upper directory.

For a booted Deployment, OverlayFS combines:

- the selected Commit's Composefs `/usr/etc` as lowerdir;
- the owning State's `etc/` as upperdir;
- the owning State's `.etc-work/` as workdir.

Ostrya-admin MUST NOT create or copy a Deployment-specific `etc/` upper.
Deployment preparation does not copy `etc/` from the previous Deployment.
Ostrya-bootup attaches the State-owned upper to the selected image at boot.

Rollback selects an earlier immutable Root/Commit but does not roll back the
State's `etc/` or `var/`. Configuration and persistent data remain as they
were in the State across Deployment changes.

The State's `etc/` and `.etc-work/` must meet OverlayFS filesystem and
exclusive-use requirements. The work directory is used only by the active
overlay and is not user configuration data.

## Alternatives considered

- Keep one `etc/` upper per Deployment and copy it during preparation.
- Use OSTree's three-way merge of old defaults, local configuration, and new
  defaults.
- Share one global `etc/` across all States.

These alternatives were rejected because they either retain unnecessary
Deployment-level copying/rollback coupling, introduce a merge policy the project
does not want, or violate State isolation.

## Consequences

- State storage contains `etc/`, `var/`, `.etc-work/`, and the Deployment
  registry.
- Deployments in one State share local configuration but use the selected
  Commit's own `/usr/etc` defaults as lowerdir.
- A configuration change made under a newer Deployment remains present after
  rollback to an older Commit.
- State deletion, snapshots, transfer, locking, backup, and GC must treat
  `etc/` as State-owned persistent data.
- The previous per-Deployment `etc/` copy algorithm and its source-selection
  question are obsolete.

## Related documents

- [State and Deployment Model](../architecture/state-and-deployment-model.md)
- [State Management](../ostrya-admin/state-management.md)
- [Bootup etc and var preparation](../ostrya-bootup/etc-and-var.md)
- [Storage Layout Specification](../specifications/storage-layout.md)
- [libostree reference](../references/libostree.md)
