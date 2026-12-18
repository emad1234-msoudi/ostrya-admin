# ADR-006: /etc Management {#adr-006}

- **Status:** Superseded by ADR-009
- **Date:** 2026-12-13 (original decision); superseded 2026-12-18
- **Decision owner:** Project owner

## Context

The original design assigned a separate `etc/` OverlayFS upper to every
Deployment and copied that upper when creating the next Deployment. Further
architecture review identified that this duplicated configuration state and
made rollback semantics more complicated than necessary.

## Original decision (superseded)

Each Deployment owned an `etc/` upper. A new Deployment copied the selected
source Deployment's upper. Ostrya did not use OSTree's three-way merge.

This section is retained to explain the historical decision only. It is not the
current architecture and MUST NOT be used as an implementation requirement.

## Superseding decision

[ADR-009](adr-009-state-scoped-etc.md) moves ownership of the mutable `etc/`
upper to the State. All Deployments in one State share it. Rollback changes the
immutable Root/Commit but leaves State-owned `etc/` unchanged.

## Consequences

The per-Deployment `etc/` directory and copy-on-deployment workflow are
removed from the current storage model. State now owns `etc/`, `var/`, and
`.etc-work/`. The selected Deployment's `/usr/etc` remains the OverlayFS
lower layer.

## Related documents

- [State and Deployment Model](../architecture/state-and-deployment-model.md)
- [ADR-009: State-scoped /etc](adr-009-state-scoped-etc.md)
- [Bootup etc and var preparation](../ostrya-bootup/etc-and-var.md)
