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

The current project profile intends the Kernel UKI to carry the kernel payload
in `.linux`. The base UKI is intended to omit embedded `.initrd` and `.cmdline`
sections so that the initramfs and deployment selection remain separately
associated through the BLS entry and PE Addon mechanism.

These are project profile decisions, not general UKI requirements. The final
profile must specify required and forbidden PE sections, metadata, architecture,
compatibility, signature policy, and validation rules.

## Initramfs PE Addon project profile

The Initramfs artifact is a PE Addon containing the initramfs payload in
`.initrd`. The current project profile excludes a kernel payload section from
the Addon. The planned `.uname` metadata relationship is intended to constrain
kernel compatibility, but a matching release string alone must not be treated as
proof of byte-level or ABI compatibility.

The exact section requirements, metadata, signature policy, compatibility
checks, and systemd-stub or alternative consumer behavior require a dedicated
specification and tests against the actual supported integration.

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
