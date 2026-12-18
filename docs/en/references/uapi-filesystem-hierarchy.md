# UAPI Linux File System Hierarchy Reference {#uapi-fsh-reference}

## Review record

- **Last reviewed:** 2026-12-16.
- **Specification:** UAPI.9 Linux File System Hierarchy, version 0.1 (work in
  progress).
- **Primary source:** [UAPI.9 current
  specification](https://uapi-group.org/specifications/specs/linux_file_system_hierarchy/).
- **Relevant locations:** “General Structure” (`/boot`, `/efi`, `/etc`, `/home`,
  `/root`); “Runtime Data” (`/run`); “Vendor-supplied Operating System
  Resources” (`/usr`); and “Persistent Variable System Data” (`/var`).
- **Claim boundary:** hierarchy semantics are external guidance. Ostrya's
  Physical Storage and State/Deployment ownership are project decisions.

## Relevant path semantics

- `/boot` contains assets used to bring up the system. It may be a separate
  filesystem; its exact role depends on the boot partition model.
- `/efi` is the conventional separate ESP mount point when another filesystem is
  used for `/boot`.
- `/run` is runtime data, normally tmpfs and writable during operation.
- `/var` is persistent variable system data; it is not synonymous with `/home`.
- `/home` contains user home directories; `/root` is the root user's home.
- `/usr` contains vendor-supplied operating-system resources.
- `/etc` contains system-specific configuration.

UAPI.1, rather than UAPI.9, defines the specific relationship between ESP,
XBOOTLDR, `$BOOT`, and the recommended `/boot` and `/efi` mount points.

## Consequences for Ostrya

Ostrya's Physical Storage `boot/` is the required mount point for XBOOTLDR.
During early boot the Physical Storage filesystem is mounted at `/sysroot` and
XBOOTLDR at `/sysroot/boot`; the same XBOOTLDR remains visible as final `/boot`.
ESP is separate at `/efi`.

The State-level `.etc-work` is persistent management storage for an OverlayFS
workdir, not a replacement for `/run`. OverlayFS independently constrains the
workdir's relationship to the upper directory.

The supported Ostrya profile maps `/home` → `/var/home`, `/root` →
`/var/roothome`, `/opt` → `/var/opt`, `/srv` → `/var/srv`, `/usr/local` →
`/var/usrlocal`, and `/mnt` → `/var/mnt`. `/tmp` → `/sysroot/tmp` is transient
and outside State `var/`. The Commit's `/var` must be empty; its targets are
created inside the owning State's `var/` during boot. `/var/home` is a real
State-local directory, not a symlink to global `/sysroot/home`.

## What this source does not decide

UAPI.9 does not decide Ostrya's State tree, Deployment identifiers, partition
policy, Sysroot mount propagation, or how State-owned data is attached. Those
are project contracts.
