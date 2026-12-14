# Linux Early Boot and Root Transition Reference {#linux-boot-reference}

## Review record

- **Last reviewed:** 2026-12-14.
- **Version/revision:** online Linux kernel documentation; no minimum kernel
  release or source commit is pinned in this reference.
- **Exact source locations:** kernel documentation sections describing
  initramfs extraction, rootfs, execution of `/init`, preparation of the real
  root, and the transition to the new root/init process.
- **Claim boundary:** this source establishes the general kernel early-userspace
  model. Ostrya's storage discovery, mount sequence, Composefs assembly, and
  root-transition contract are project-specific; exact helper behavior must be
  checked against the selected kernel and initramfs environment.

## Source and scope

Primary source: [Linux kernel documentation: ramfs, rootfs, and
initramfs](https://docs.kernel.org/filesystems/ramfs-rootfs-initramfs.html).

This reference records the kernel-level early userspace model relevant to
Ostrya-bootup. It does not prescribe a particular initramfs framework.

## Initramfs and early userspace

The kernel extracts the initramfs archive into rootfs and executes /init as PID
1 when present. Early userspace is responsible for locating and mounting the
real root and preparing the system to continue booting.

The kernel documentation describes transitioning to the prepared root and
executing the new init. The exact helper and namespace mechanics depend on the
chosen userspace environment.

## Ostrya-bootup implications

Ostrya-bootup owns the project-controlled sequence from initramfs through
Composefs root assembly and root transition. Responsibilities include storage
discovery, Deployment resolution, repository/image resolution, persistent State
attachment, /etc construction, runtime mount preparation, and final transition.

The kernel's initramfs documentation establishes the general early-userspace
role; it does not define Ostrya's storage locator, kernel command-line grammar,
Composefs mount options, /sysroot preservation, or success-record format.
