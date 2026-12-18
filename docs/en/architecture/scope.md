# Project Scope and Goals {#project-scope}

## Project goal

The goal is to provide a robust, repository-backed system-management
architecture for an immutable or image-based Linux operating system whose
runtime root is assembled from Composefs content.

The design aims to combine mature operating-system lifecycle management
capabilities with a Composefs-native deployment and boot model. libostree is an
important behavioral and API reference for general administrative capabilities,
but Ostrya is not intended to reproduce OSTree's storage model or copy its
implementation mechanically.

## In-scope capabilities

### Ostrya-admin

Ostrya-admin is a Rust library responsible for managing one Sysroot context per
library instance. It must support both offline and online operation.

Its intended capability areas include:

- Physical-storage and Sysroot initialization, inspection, validation, and
  lifecycle management.
- State creation, inspection, and removal.
- Deployment creation, inspection, preparation, activation for a future boot,
  and removal.
- Upgrade workflows that use the Ostrya library's repository and transfer
  capabilities rather than reimplementing repository operations.
- Deployment history, retention, pinning, and rollback-related policy.
- Runtime detection, including identification of the booted deployment.
- Sysroot-level coordination, locking, and transaction safety.
- BLS boot-entry lifecycle management.
- Conventional Kernel and Initramfs artifact lifecycle management and reference
  tracking.
- Deployment and boot-artifact garbage collection.
- Recovery and reconciliation of incomplete administrative operations.

The exact public API and the division into Rust modules are not defined by this
foundation document.

### Ostrya-bootup

Ostrya-bootup is responsible for the complete project-controlled boot-time
root-preparation flow, including:

- Discovering and accessing the required physical storage.
- Resolving the deployment selected for the current boot.
- Validating the deployment metadata and required references.
- Resolving the corresponding commit and Composefs image through Ostrya.
- Mounting and assembling the final Composefs-based root.
- Attaching State-level `/var` and constructing `/etc` from the selected image's
  `/usr/etc` lower and the State's shared upper.
- Performing the root transition.
- Reporting whether its defined boot and root-assembly procedure completed
  successfully.

The exact initramfs integration, mount ordering, error handling, and recovery
protocol require detailed specifications.

### Ostrya repository library

Ostrya remains the repository and content layer. Ostrya-admin should use its
APIs for repository operations, including the relevant commit retrieval and
content access workflows. Ostrya-bootup should use the supported Ostrya
interfaces needed to resolve and access the image required for boot.

The system-management architecture must not assume unverified API names or
capabilities. API-level claims must be checked against the selected Ostrya
revision.

## Explicitly out of scope

The following are not responsibilities of Ostrya-admin or Ostrya-bootup:

- Installing a bootloader.
- Building or compiling a bootloader.
- Replacing, patching, or modifying bootloader binaries.
- Managing a bootloader's private configuration format or internal settings.
- Providing a legacy BIOS or CSM boot path in the current project scope.

The project manages boot entries and the boot artifacts associated with its
deployments according to applicable UAPI specifications. This does not grant it
ownership of the bootloader itself.

## Compatibility goals

The architecture is intended to be independent of a particular bootloader
implementation where the selected bootloader supports the required standard
interfaces and artifact behavior. systemd-boot is not the architectural owner or
mandatory implementation of the design. Visor is a potential external bootloader
integration target, subject to demonstrated support for the required
specifications and behavior.

The storage design must not depend on Btrfs-only features. ext4 and Btrfs are
explicit compatibility targets. Additional filesystems may be considered when
their semantics satisfy the requirements of the implementation.

## Non-goals and cautions

- This document does not promise that every libostree feature will be
  implemented. Feature parity must be tracked and justified explicitly.
- It does not define a final storage ABI or stable on-disk format.
- It does not claim that a deployment is bootable merely because its metadata
  exists; required artifacts and boot entries must also be valid.
- It does not equate successful root assembly with the health of every userspace
  service started afterward.
- It does not assume that writing a BLS entry alone selects it as the default
  boot entry. Selection behavior is an explicit integration concern that must be
  specified without violating the bootloader-independence boundary.
