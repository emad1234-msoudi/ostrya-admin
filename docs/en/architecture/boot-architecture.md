# UEFI Boot and Boot Artifact Architecture {#uefi-boot-architecture}

## UEFI-only support

The current supported firmware architecture is UEFI. Legacy BIOS and CSM boot
are not supported targets in this design.

The external UEFI Boot Manager is an integration dependency, not a component
owned by Ostrya-admin or Ostrya-bootup. The project does not install, build,
patch, replace, or modify the Boot Manager binary or its private configuration.

Ostrya-admin does manage the project's BLS entries and Deployment-associated
boot artifacts using the applicable UAPI specifications.

## Artifact separation

The agreed boot-artifact model separates three identities:

1. **Kernel artifact** — a UKI containing the kernel payload.
2. **Initramfs artifact** — a PE Addon containing the initramfs payload.
3. **Deployment boot entry** — a BLS Type #1 entry associating a Deployment with
   the required Kernel and Initramfs artifacts.

A Deployment selects one Kernel UKI and one Initramfs PE Addon in the baseline
project policy. Multiple Deployments may share either artifact when their
content identity and compatibility requirements permit it.

Figure: Independent artifact sharing {#artifact-sharing}

```mermaid
flowchart TD
    A["Deployment A"] --> K1["Kernel UKI K1"]
    A --> I1["Initramfs Addon I1"]
    B["Deployment B"] --> K1
    B --> I2["Initramfs Addon I2"]
    C["Deployment C"] --> K2["Kernel UKI K2"]
    C --> I1
```

This separation is project architecture. It must not be confused with
requirements imposed by UAPI or with behavior of a particular bootloader.

## BLS Type #1 and PE Addons

The project uses UAPI Boot Loader Specification Type #1 entries. The UAPI
specification defines the `extra` key for additional resources and recognizes PE
Addon files with the `.addon.efi` suffix in the applicable UKI entry context.
This is a UAPI-defined facility, not a claim specific to systemd-boot.

Illustrative entry:

```ini
title Ostrya - Deployment <deployment-id>
version <kernel-version>
architecture <efi-architecture>
uki /EFI/Ostrya/Kernels/<kernel-id>.efi
extra /EFI/Ostrya/Initramfs/<initramfs-id>.addon.efi
options rd.ostrya.deployment=<deployment-id>
```

This is illustrative, not a finalized BLS template. Exact paths, entry
placement, repeated-key handling, and bootloader integration constraints belong
in the Boot Entry specification.

References: [UAPI Boot Loader
Specification](https://uapi-group.org/specifications/specs/boot_loader_specification/)
and [UAPI Unified Kernel
Image](https://uapi-group.org/specifications/specs/unified_kernel_image/).

## UKI project profile

The Ostrya Kernel UKI profile contains exactly one payload section: `.linux`. It
deliberately omits `.osrel`, `.uname`, `.initrd`, and `.cmdline`. The UKI
therefore carries the kernel, but not the initramfs, OS metadata, or a baked-in
kernel command line.

This is a project profile, not a general UKI requirement. UAPI.5 requires
`.linux` for a UKI and makes other sections optional. The target EFI
architecture is recorded in the BLS entry's `architecture` key rather than
duplicated in UKI metadata.

## Initramfs PE Addon project profile

The Initramfs artifact is a PE Addon containing exactly one payload section:
`.initrd`. It excludes `.linux`, `.uname`, `.cmdline`, and other optional
sections. Kernel/initramfs compatibility is validated by Ostrya-admin using
build inputs and compatibility data external to the PE sections; `.uname` is not
part of the current profile.

Ostrya-admin signs both finalized PE artifacts before publication. The exact
signing backend, trust roots, key custody, rotation, and revocation policy
remain part of the security design. The actual Boot Manager and EFI-stub
consumer behavior must still be tested.

## Artifact identity and reuse

Artifact management must distinguish at least the hash of the kernel payload
section, the hash of the initramfs payload section, the hash of the complete UKI
or Addon PE file, and metadata/signature identity.

Equal payload hashes alone do not prove that two PE artifacts are
interchangeable. Architecture, metadata, section layout, compatibility, and
signing policy must participate in reuse decisions.

## Boot selection and bootloader independence

A BLS entry describes a boot entry; creating or updating an entry does not
automatically establish a universal persistent-default-selection mechanism.
Ostrya-admin must use a documented, bootloader-compatible selection integration
without modifying bootloader-private configuration.

The compatibility contract must be evaluated separately for each external
bootloader. systemd-boot is one possible implementation, not the normative owner
of the architecture. Visor is a potential integration target whose capabilities
must be established from its own specification and implementation.

## Garbage-collection implications

Artifact sharing requires reference-aware cleanup. Removing one Deployment must
not delete a UKI or Addon still referenced by another protected Deployment. GC
must also account for booted and next-boot Deployments, retained and pinned
Deployments, BLS entries, in-progress operations, and recovery references.

## Boot success boundary

For Ostrya, boot success is reached when Ostrya-bootup has completed its
required boot procedure and root assembly, including the root transition. Later
userspace service health is outside this success definition.

The exact durable success record and its relationship to runtime booted
Deployment detection must be specified separately.
