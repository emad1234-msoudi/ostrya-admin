# Linux OverlayFS Reference {#overlayfs-reference}

## Review record

- **Last reviewed:** 2026-12-14.
- **Version/revision:** online Linux kernel OverlayFS documentation; no kernel
  release or source commit is pinned in this reference.
- **Exact source locations:** OverlayFS documentation sections covering
  upperdir/workdir placement and same-filesystem requirements, mount behavior,
  whiteouts, opaque directories, xattrs, copy-up, and relevant feature options.
- **Claim boundary:** kernel requirements must be checked against the minimum
  and supported kernel versions selected by the project. The proposed
  State-level workdir and Deployment upperdir arrangement is Ostrya policy and
  remains subject to that kernel constraint.

## Source and scope

Primary source: [Linux kernel OverlayFS
documentation](https://docs.kernel.org/filesystems/overlayfs.html).

This reference records OverlayFS properties constraining Ostrya's
Deployment-specific /etc design.

## Upper and work directories

OverlayFS combines lower and upper directory trees. Its workdir must be a
directory on the same filesystem as upperdir. This is a kernel requirement. A
State-level workdir on a different filesystem from a Deployment's etc upper is
invalid, regardless of userspace locking.

Ostrya uses the Deployment's etc directory as upperdir and the owning State's
.etc-work directory as workdir. The physical layout must keep these paths on the
same filesystem.

## Concurrency and lifecycle

The same State workdir must not be used by multiple active OverlayFS mounts
concurrently. The Admin/Bootup lock and mount-lifetime contract must enforce
exclusive use and prevent cleanup while the overlay is active.

The exact behavior of OverlayFS whiteouts, opaque directories, xattrs, copy-up,
metacopy, and kernel-version-specific features must be reviewed when defining
the Deployment etc-copy algorithm. A normal recursive copy must not be assumed
to preserve all upper-layer semantics.

## What this source does not decide

OverlayFS does not choose Ostrya's State path, etc copy source, Deployment
identity, transaction journal, or GC policy. Those are project-specific.
