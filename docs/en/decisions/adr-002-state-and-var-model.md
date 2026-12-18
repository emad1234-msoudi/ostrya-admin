# ADR-002: State and var Model {#adr-002}

- **Status:** Accepted
- **Date:** 2026-12-13
- **Decision owner:** Project owner

## Context

The system may host independent OS installation contexts within one Sysroot.
Persistent data must survive Deployment switches without being shared
accidentally across unrelated States.

## Decision

A State is an independent OS installation context. Each State owns exactly one
independent var/ directory. Deployments belonging to the same State share that
var/. Different States never share var/, and var/ is not created per Deployment.
A State may exist without any Deployment.

The State also owns one persistent `etc/` upper and the `.etc-work/` directory
used by its active `/etc` OverlayFS mount. The upper and workdir must be on the
same filesystem and must not be used by concurrent overlay mounts.

## Alternatives considered

- One global var shared by every State.
- One var per Deployment.
- One State var shared across all States.
- A temporary /run workdir for a persistent OverlayFS upper.

These alternatives were rejected because they violate State isolation or
conflict with OverlayFS filesystem/lifetime constraints.

## Consequences

The supported profile adopts the FHS mapping `/home` → `/var/home`, `/root` →
`/var/roothome`, `/opt` → `/var/opt`, `/srv` → `/var/srv`, `/usr/local` →
`/var/usrlocal`, and `/mnt` → `/var/mnt`; `/tmp` → `/sysroot/tmp` is transient
and outside State `var/`. Commit `/var` is empty, and target directories are
created in State `var/` during boot. `/var/home` is a real State-local
directory, not a symlink to global `/sysroot/home`. The physical location and
metadata of State are also not fully fixed. The OverlayFS workdir lifecycle,
lock ownership, and stale-work recovery require implementation-level
specification and tests.

## Related documents

- [State and Deployment Model](../architecture/state-and-deployment-model.md)
- [Storage Layout Specification](../specifications/storage-layout.md)
- [Lock Protocol](../specifications/lock-protocol.md)
- [OverlayFS reference](../references/overlayfs.md)
