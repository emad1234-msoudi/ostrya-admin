# Final Root Transition {#ostrya-bootup-switch-root}

## Purpose and preconditions

The root transition transfers execution from initramfs to the root assembled
from the selected Deployment's Composefs image. It is not a Deployment switch
operation; selection and assembly have already occurred.

Do not begin transition until the Deployment, Commit, and image are validated;
Composefs is mounted; the owning State's `var/` and State-scoped `/etc` overlay
are attached; runtime/API filesystems are prepared; required mounts are visible
in the continuing mount namespace; and Physical Storage can be preserved through
runtime /sysroot.

## Linux root-transition semantics

The Linux kernel initramfs documentation describes the initial process as
responsible for locating/mounting the real root and handing control to an init
process there. It documents pivot_root() and switch-root-style handoff.
Ostrya-bootup adopts this responsibility but does not mandate a specific
userspace utility, syscall sequence, or Rust API here.

The implementation must choose a mechanism compatible with the initramfs runtime
and ensure required mounts survive the handoff.

Reference: [Linux kernel ramfs, rootfs, and initramfs
documentation](https://docs.kernel.org/filesystems/ramfs-rootfs-initramfs.html).

## Required effects

The transition must:

1. make the assembled Composefs root the process root;
2. ensure required mounts are attached at final paths;
3. preserve Physical Storage through runtime /sysroot;
4. retain /run, /dev, /proc, and /sys as required;
5. execute the final root's designated init; and
6. not return to the old initramfs path after successful handoff.

The init executable and path belong to the selected OS image. Do not hard-code a
distribution-specific init path unless the system contract explicitly requires
it. Verify that the expected executable exists and is executable before
transition.

## Physical Storage and /sysroot

/sysroot is a runtime mountpoint concept; it does not imply an on-disk top-level
sysroot directory. The mount graph must specify how Physical Storage remains
accessible after Composefs becomes /. It must not replace the Composefs root,
hide Physical Storage under the new root, leave required State/repository paths
only in discarded initramfs, or expose a temporary staging path as a stable disk
path.

The final mount table and propagation rules belong in Storage Layout and
Admin/Bootup contract specifications.

## Completion and failure

Bootup success is successful completion of the root transition, not full
userspace readiness. Later service failures do not retroactively mean root
assembly failed.

Durable Deployment outcomes belong to the owning State's `deployments.toml`;
there is no separate XBOOTLDR `boot-success.toml` in the current model. The
exact registry schema, reader/validation semantics, writer, and Admin/Bootup handoff remain open under
OQ-035. A failure to persist an outcome must not undo a root transition that
already succeeded. Do not assume the external Boot Manager interprets the State
registry.

A failure before/during handoff must not be reported as success. Preserve the
selected Deployment, failed phase, and underlying error in diagnostics. Never
silently fall back to another Deployment.

## Open questions

Exact transition mechanism; staging/final mountpoints; Physical Storage and
/sysroot mount graph; mount propagation/namespace; init discovery; and the State
registry writer/handoff contract (OQ-035).
