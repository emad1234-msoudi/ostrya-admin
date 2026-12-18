# Ostrya-bootup Boot Flow {#ostrya-bootup-boot-flow}

## Purpose and preconditions

This document defines the ordered path from initramfs entry through root
transition. It excludes firmware BootOrder, Boot Manager menu policy, and
administrative Deployment creation/activation.

The external UEFI Boot Manager has already selected a BLS Type #1 entry and
loaded the referenced conventional Kernel Artifact and Initramfs Artifact
through the entry's `linux` and `initrd` fields. The kernel enters initramfs
with the Deployment selector and Physical Storage locator supplied by the boot
contract. Their exact kernel command-line grammar remains a separate
specification item.

## Ordered procedure

1. **Initialize initramfs.** Start the early userspace required for device
   discovery, filesystem support, diagnostics, and mounting.
2. **Parse boot inputs.** Validate the Sysroot identity/locator and Deployment
   selector. Reject missing, duplicated, malformed, or contradictory values.
3. **Discover Physical Storage.** Resolve exactly one installation and mount its
   Physical Storage at `/sysroot`.
4. **Discover mandatory XBOOTLDR.** Validate the assigned partition and mount it
   at `/sysroot/boot`. Never use the underlying unmounted `boot/` directory or
   fall back to ESP.
5. **Resolve Sysroot boot inventory.** Read and validate
   `/sysroot/boot/ostrya/<sysroot-uuid>/deployment.toml`; verify the selected
   Deployment has the expected BLS/Kernel/Initramfs association. The inventory
   is authoritative metadata, not runtime Booted status.
6. **Resolve Deployment and State.** Locate and validate the Deployment's
   `deploy.toml`, confirm State ownership, and resolve the State's `var/`,
   `etc/`, `.etc-work/`, and `deployments.toml` registry.
7. **Resolve repository content.** Open the local Ostrya repository through
   public Ostrya APIs, resolve the Commit and Composefs image, and verify
   required backing content. Baseline boot performs no remote update fetch.
8. **Assemble root.** Mount the Composefs image, attach State `var/`, and
   construct `/etc` using image `/usr/etc` as lower, the State's shared `etc/`
   upper, and State `.etc-work/` as workdir.
9. **Prepare runtime filesystems.** Prepare `/run`, `/dev`, `/proc`, `/sys`, and
   other required runtime interfaces.
10. **Preserve storage mounts.** Keep Physical Storage accessible at runtime
    `/sysroot` and the same XBOOTLDR visible at final `/boot`; preserve the ESP
    at `/efi` where required.
11. **Transition root.** Make the assembled Composefs root the process root and
    execute its designated init.
12. **Publish boot outcome and runtime identity.** Record the Deployment's
    durable boot outcome in the owning State's `deployments.toml` when the State
    registry is safely available. Publish current Booted identity under
    `/run/ostrya/` only after successful root transition. The persistent outcome
    is historical and is not the current Booted marker.

## Runtime identity and GC protection

Bootup owns current Booted identity publication. It must not write a persistent
`booted = true` field into Deployment or XBOOTLDR inventory metadata. Admin uses
the runtime evidence under `/run/ostrya/` to protect the running Deployment. The
early-boot protection handoff must prevent GC from removing resources between
initial resolution and publication of runtime identity.

## Success boundary

Bootup succeeds after the selected Deployment and content are validated,
Composefs and persistent data are assembled, required mounts are ready, and root
transition completes. Later failure of an ordinary userspace service is not by
itself a Bootup failure.

## Failure behavior

A fatal failure before root transition leaves control in the initramfs error
path. Bootup reports a classified failure and does not silently select another
Deployment, Commit, Sysroot, or BootStore. Automatic fallback and rollback
remain external Boot Manager or separately approved policy.

## Detailed contracts

- [Physical Storage and BootStore Discovery](storage-discovery.md)
- [Deployment and State Resolution](deployment-resolution.md)
- [Commit and Image Resolution](commit-and-image-resolution.md)
- [Composefs Root Assembly](composefs-root-assembly.md)
- [etc and var Preparation](etc-and-var.md)
- [Final Root Transition](switch-root.md)
