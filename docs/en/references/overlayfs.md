# Linux OverlayFS Reference {#overlayfs-reference}

## Review record

- **Last reviewed:** 2026-12-18.
- **Version/revision:** Linux source snapshot
  `0c2bc7e77f8a46125d6da37a048612fe7dd4be24` (Linux 7.4-rc7, 2026-12-13).
  [Pinned OverlayFS
  documentation](https://github.com/torvalds/linux/blob/0c2bc7e77f8a46125d6da37a048612fe7dd4be24/Documentation/filesystems/overlayfs.rst).
- **Exact source locations:** “Directories” (upperdir/workdir same-filesystem
  requirement); “Upper and Lower”; and sections on whiteouts, opaque
  directories, xattrs, copy-up, and feature options.
- **Claim boundary:** kernel requirements must be checked against the minimum
  and supported kernel versions selected by the project. The State-level
  upper/workdir arrangement is Ostrya policy and remains subject to that kernel
  constraint.

## Source and scope

Primary source: [Linux kernel OverlayFS
documentation](https://docs.kernel.org/filesystems/overlayfs.html).

This reference records OverlayFS properties constraining Ostrya's State-scoped
`/etc` design.

## Upper and work directories

OverlayFS combines lower and upper directory trees. Its workdir must be an
empty directory on the same filesystem as upperdir when the overlay is mounted.
This is a kernel requirement. A State-level workdir on a different filesystem
from its State-owned `etc/` upperdir is invalid, regardless of userspace locking.

Ostrya uses the owning State's `etc/` directory as upperdir and the same State's
`.etc-work/` directory as workdir. The physical layout must keep these paths on
the same filesystem. The upper is shared across Deployments in that State; it is
not a per-Deployment directory.

## Concurrency and lifecycle

The same State workdir must not be used by multiple active OverlayFS mounts
concurrently. The Admin/Bootup lock and mount-lifetime contract must enforce
exclusive use and prevent cleanup while the overlay is active.

The exact behavior of OverlayFS whiteouts, opaque directories, xattrs, copy-up,
metacopy, and kernel-version-specific features must be reviewed when defining
the State `etc/` initialization or migration path. A normal recursive copy must
not be assumed to preserve all upper-layer semantics when data is imported.

## What this source does not decide

OverlayFS does not choose Ostrya's State path, State `etc/` lifecycle,
Deployment identity, transaction journal, or GC policy. Those are
project-specific.
