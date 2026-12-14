# Boot Entry Management {#boot-entry-management}

## Purpose

Ostrya-admin owns the lifecycle of the project's BLS Type #1 entries. It
creates, validates, updates, enumerates, and removes entries that associate
Deployments with the boot artifacts required to start them.

This responsibility does not make Ostrya-admin the bootloader installer or
owner.

## Ownership boundary

Ostrya-admin must not install, build, replace, patch, update, or internally
configure an external UEFI bootloader. It must not rewrite bootloader-private
configuration or generate vendor-specific configuration as a substitute for BLS.

The external bootloader is selected and maintained outside this project. A
compatible implementation may be systemd-boot, Visor, or another UEFI
bootloader, provided its actual behavior satisfies the integration contract.

## BLS Type #1 entries

The project uses BLS Type #1 entries as the boot-entry representation. Entries
associate a Deployment with one Kernel UKI and one Initramfs PE Addon in the
baseline project profile.

The owner has explicitly confirmed that the UAPI BLS specification defines the
`extra` key for additional EFI executable material, including PE Addon use. This
is a standards-level facility; it must not be described as an invention specific
to systemd-boot.

An illustrative entry is:

```ini
title Ostrya - Deployment <deployment-id>
version <kernel-version>
architecture <efi-architecture>
uki /EFI/Ostrya/Kernels/<kernel-artifact-id>.efi
extra /EFI/Ostrya/Initramfs/<initramfs-artifact-id>.addon.efi
options rd.ostrya.deployment=<deployment-id>
```

This example is not the final normative template. Exact path syntax, entry
placement, version/sort behavior, options encoding, and boot counting are
specified in the BLS Entry Format document.

Primary standard: [UAPI Boot Loader
Specification](https://uapi-group.org/specifications/specs/boot_loader_specification/).

## Entry lifecycle

The Admin library must support:

- creating an entry for a fully prepared Deployment;
- validating the entry's syntax and referenced artifacts;
- associating an entry with the Deployment ID;
- updating an entry through a safe replacement procedure;
- enumerating project entries and detecting missing or orphaned references;
- removing an entry when its Deployment is safely removed;
- preserving entries required by the booted, next-boot, retained, pinned, or
  recovery-protected Deployments.

A BLS entry must not be published before its referenced artifacts are durable
and validated.

## Next-boot selection

BLS entry creation and next-boot selection are distinct. BLS specifies entry
data, but the mechanism that chooses a persistent default or one-time entry may
differ between bootloader implementations.

Ostrya-admin must provide a bootloader integration boundary that can determine
whether the selected implementation supports the required selection operation
through a documented, non-private interface. The project must not claim a
universal BLS API for changing the bootloader's persistent default.

If a bootloader cannot provide the required selection contract without private
configuration modification, it is not compatible with that activation mode
unless the owner approves a different integration boundary.

## Entry integrity and trust

The BLS entry is a mutable file and may contain the Deployment ID and kernel
options consumed by initramfs. Secure Boot authentication of a UKI or PE Addon
must not be assumed to authenticate the BLS text file or its options.

The security specification must define how Admin validates entry contents, how
the Deployment ID is bound to trusted metadata, and whether the platform
requires protection against unauthorized edits to BLS entries.

## Garbage-collection relationship

A BLS entry is a reference to boot resources and a Deployment. GC must parse or
otherwise account for the project's entry inventory, but must not rely on BLS
files as the sole source of truth. Protected Deployments and in-progress
operations must remain roots even if an entry is temporarily absent during a
recoverable transaction.

Orphaned entries must be reported and reconciled safely. GC must not silently
delete an entry that may be the only valid boot path for the running or
next-boot system.

## libostree comparison

OSTree generates BLS-style deployment entries and, depending on its configured
bootloader integration, may also regenerate native configuration for bootloaders
that do not consume BLS directly. That behavior is specific to OSTree's
compatibility strategy.

Ostrya adopts management of BLS entries but explicitly excludes bootloader
installation and private bootloader configuration management. The project
requires compatible bootloaders to consume the defined BLS and artifact profile.

Primary references:
- [UAPI Boot Loader
  Specification](https://uapi-group.org/specifications/specs/boot_loader_specification/)
- [OSTree deployment
  documentation](https://github.com/ostreedev/ostree/blob/main/docs/deployment.md)
- [OSTree Sysroot
  API](https://ostreedev.github.io/ostree/reference/ostree-Root-partition-mount-point.html)

## Open questions

- What is the exact BLS entry filename and stable naming scheme?
- Which UAPI fields are mandatory in the project profile?
- Which bootloader-independent API selects the next-boot entry?
- How is one-time boot selection represented?
- What is the required policy for malformed, duplicated, or unknown BLS entries?
- How are BLS entry updates made durable across power loss?
