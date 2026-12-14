# UAPI Linux File System Hierarchy Reference {#uapi-fsh-reference}

## Review record

- **Last reviewed:** 2026-12-14.
- **Version/revision:** UAPI.9 version 0.1 (Work in progress); specification
  repository snapshot `791eb86a3b8636e0a8b21f714dcd822e7c459610` (2026-12-14).
  [Pinned
  source](https://github.com/uapi-group/specifications/blob/791eb86a3b8636e0a8b21f714dcd822e7c459610/specs/linux_file_system_hierarchy.md).
- **Exact source locations:** “General Structure” (`/boot`, `/efi`, `/etc`,
  `/home`, `/root`); “Runtime Data” (`/run`); “Vendor-supplied Operating System
  Resources” (`/usr`); and “Persistent Variable System Data” (`/var`).
- **Claim boundary:** hierarchy semantics are external guidance. Ostrya's
  Physical Storage layout and State/Deployment ownership are project decisions
  and must not be presented as requirements imposed by UAPI.9.

## Source and scope

Primary source: [UAPI.9 Linux File System
Hierarchy](https://uapi-group.org/specifications/specs/linux_file_system_hierarchy/).

This document describes the portions relevant to Ostrya's storage and root
assembly design. UAPI.9 is a modern hierarchy specification, not a complete
deployment-specific mount table.

## Relevant path semantics

- /boot contains kernels and other assets used to bring up the system. On EFI
  systems it may be the ESP, but this is not universally required.
- /efi is the preferred mount point when the ESP is maintained separately from
  the boot partition; tooling should look there first and fall back to /boot
  only under the conditions stated by UAPI.9.
- /run is runtime data, normally tmpfs, flushed on boot and always writable.
- /var is persistent, variable system data, generally writable during normal
  operation; some installations may make it ephemeral.
- /home contains normal user home directories and is not synonymous with /var.
- /root is the root user's home and is outside /home.
- /usr contains vendor-supplied operating-system resources.
- /etc contains system-specific configuration and may be read-only.

## Consequences for Ostrya

The architecture must not equate Physical Storage's boot/ directory with the ESP
or UAPI $BOOT without an explicit mount/partition design. The independent State
var model must define how the final root exposes /var. The placement of /home,
/root, /opt, and other persistent paths requires an explicit policy; it must not
be guessed by placing all of them below State var.

The State-level .etc-work directory is persistent management storage for an
OverlayFS workdir, not a replacement for /run. The kernel's OverlayFS
requirements independently constrain its placement relative to upperdir.

## What this source does not decide

UAPI.9 does not decide Ostrya's State directory tree, Deployment identifiers,
partitioning scheme, Sysroot mount propagation, or how State-owned data is
attached. Those are project contracts and remain subject to owner approval.
