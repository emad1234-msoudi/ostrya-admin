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

Ostrya's project-specific persistent path profile is informed by the official
[OSTree adapting-existing
guidance](https://ostreedev.github.io/ostree/adapting-existing/), not mandated
by UAPI.9:

| Image path   | Persistent target |
| ------------ | ----------------- |
| `/home`      | `/var/home`       |
| `/opt`       | `/var/opt`        |
| `/srv`       | `/var/srv`        |
| `/root`      | `/var/roothome`   |
| `/usr/local` | `/var/usrlocal`   |
| `/mnt`       | `/var/mnt`        |
| `/tmp`       | `/sysroot/tmp`    |

The first six targets are inside the State's shared `var/`; `/tmp` is backed by
Physical Storage `tmp/` exposed through `/sysroot`. The Commit must contain an
empty `/var`, and the listed image paths are symlinks to their targets. This is
an Ostrya profile decision, not an FHS or UAPI.9 requirement. The complete
ownership and mount contract is in the [State and Deployment
Model](../architecture/state-and-deployment-model.md).

## What this source does not decide

UAPI.9 does not decide Ostrya's State tree, Deployment identifiers, partition
policy, Sysroot mount propagation, or how State-owned data is attached. Those
are project contracts.
