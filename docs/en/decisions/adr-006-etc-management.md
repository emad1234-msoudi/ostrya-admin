# ADR-006: Deployment etc Management {#adr-006}

- **Status:** Superseded by
  [ADR-009](adr-009-state-scoped-etc-and-deployment-outcomes.md)
- **Date:** 2026-12-13

> Historical record only. This ADR preserves the former per-Deployment `/etc`
> upper and copy-on-preparation decision. It is not the current architecture;
> ADR-009 and the current State/Deployment specifications are authoritative.
- **Decision owner:** Project owner

## Context

Each Deployment needs independent local configuration while vendor configuration
is supplied by the immutable image. A new Deployment needs a defined starting
point for local configuration.

## Original decision (historical; superseded)

Each Deployment owns its own etc upper data. The lower layer is /usr/etc from
the Composefs image. When a new Deployment is created, Admin copies the etc
upper data from the selected source Deployment. The copy occurs during
Deployment creation/preparation, not during boot.

The project does not adopt OSTree's three-way /etc merge workflow.

The State owns a .etc-work directory used as the OverlayFS workdir for its
active /etc overlay. It must be on the same filesystem as the Deployment etc
upper and be exclusively owned by one active overlay at a time.

## Alternatives considered

- Share one mutable /etc across all Deployments.
- Run a three-way merge during upgrade.
- Use a transient /run workdir with a persistent upper.
- Copy ordinary file contents without preserving OverlayFS metadata.

These were rejected because they undermine Deployment isolation, conflict with
the chosen copy model, or fail OverlayFS constraints.

## Consequences

The copy implementation must preserve whiteouts, opaque directory markers,
xattrs, ACLs, ownership, permissions, and relevant security labels. Atomic
publication, crash recovery, and source Deployment selection remain to be
specified and tested. Ordinary recursive copying is not sufficient evidence.

## Related documents

- [Deployment management](../ostrya-admin/deployment-management.md)
- [etc and var boot preparation](../ostrya-bootup/etc-and-var.md)
- [Storage Layout Specification](../specifications/storage-layout.md)
- [OverlayFS reference](../references/overlayfs.md)
