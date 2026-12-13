# Ostrya Project Architecture Context

This file preserves the owner's confirmed project context for AI agents. It is
orientation and decision context, not a substitute for the detailed Architecture
Design Specification (ADS), upstream source verification, or future normative
specifications.

## 1. Project purpose

Ostrya is an immutable operating-system architecture built around the Ostrya
repository library and Composefs images. The project develops two management and
boot components:

- **Ostrya-admin** — a Rust library responsible for operating-system installation
  management and lifecycle management around a Physical Storage / Sysroot.
- **Ostrya-bootup** — the boot-time component responsible for the complete early
  boot and root-assembly process, from initramfs through transition to the final
  root.

The repository `ostrya-admin` is currently intended to hold the complete,
maintained architecture documentation for these components and their shared
contracts. Documentation is being developed before implementation. Do not imply
that proposed behavior is already implemented.

## 2. Component boundaries

### Ostrya repository library

Ostrya owns repository-level functionality, including commits, objects, repository
operations, Composefs image objects or attachments, and repository-level verification
and garbage collection. Ostrya-admin should use Ostrya's APIs for repository
operations rather than reimplementing the repository.

The reference version identified by the owner is Ostrya 0.20.0 at commit
`43fe5f7960e47e66d665738fbd5e8c69dc701d0e`. Verify the actual API and source at
that revision before documenting specific functions or behavior.

### Ostrya-admin

Ostrya-admin is a library, not a CLI and not inherently a permanently running
daemon. A CLI or other front end may use it, but is not the library's identity.

Its responsibilities include:

- managing one Sysroot per OstryaAdmin instance; one instance does not manage
  multiple Sysroots;
- initializing, opening, inspecting, validating, and managing the Sysroot;
- supporting both offline management and management of a currently booted system;
- managing States and their Deployments;
- creating and deleting Deployments;
- coordinating upgrades by using Ostrya repository APIs to obtain commits and then
  preparing Deployments;
- separating Deployment creation/preparation from selecting it for the next boot;
- managing rollback by selecting an existing Deployment for a subsequent reboot,
  following appropriate libostree lifecycle concepts where applicable;
- detecting the booted Deployment and managing runtime-sensitive system state;
- providing locking and transaction safety;
- managing Boot Entries and the related boot artifacts;
- managing Deployment GC and boot-artifact GC while protecting all live or retained
  references.

A Deployment can be created and fully prepared without becoming the Deployment
selected for the next boot. Switching to another Deployment requires a reboot and
boot selection; the running root is not replaced in place.

### Ostrya-bootup

Ostrya-bootup owns the complete boot-time process and root assembly, from initramfs
to the final root transition. Its responsibilities include resolving the selected
Deployment, validating the required metadata and resources, resolving the relevant
Composefs image through Ostrya, preparing the final root, attaching the State's
persistent data, constructing the Deployment-specific /etc view, and performing
the root transition.

Ostrya-bootup does not perform administrative Deployment creation, deletion,
upgrade, rollback management, or garbage collection.

Boot success for this architecture is reached when Ostrya-bootup has completed its
boot preparation and root assembly successfully and completed the transition to
the final root. Later userspace service health is not part of this boot-success
criterion unless a future owner-approved decision changes it.

### External UEFI bootloader

The system is UEFI-only in the current support scope. Legacy BIOS/CSM is not
supported.

Installing, building, internally configuring, updating, or modifying the
bootloader itself is outside the responsibility of both Ostrya-admin and
Ostrya-bootup.

Ostrya-admin does manage the boot entries and related artifacts using the
applicable UAPI Boot Loader Specification (BLS) contracts. This includes BLS
Type #1 entry management and the project's UKI / PE Addon artifact lifecycle.
A compatible external bootloader may be systemd-boot or another implementation,
including the owner's proposed Visor project, provided its actual capabilities
meet the required contracts. Do not assume Visor behavior without source evidence.

The owner specifically states that UAPI BLS defines the `extra` key and its use
for additional EFI executable material such as a PE Addon. Do not repeat an
unverified claim that `extra` is non-standard. Verify the exact current UAPI
specification and cite it.

## 3. Physical Storage and root model

The powered-off on-disk storage model includes a Physical Storage filesystem with
the principal areas:

```text
Physical Storage
├── boot/
├── state/
└── ostrya/
    └── repo/
```

The exact complete path layout and partition/mount relationships remain subject
to the formal storage specification.

The system is UEFI-only. The system's `/boot` directory is a directory in the
system storage layout; it is not itself the EFI System Partition. The ESP is a
separate EFI partition mounted into the running system at its designated mount
point. The exact mount point, relationship to UAPI `$BOOT`, and placement of
BLS entries, UKIs, and Addons must be specified against UAPI and the chosen
bootloader contract.

The final operating-system root is assembled from a Composefs image, not from an
OSTree-style mutable checkout. The physical storage remains available after the
root transition in the intended sysroot-style model; exact runtime mount flags
and mount topology remain to be specified.

Do not assume Btrfs-only functionality. The storage design is intended to work
across supported conventional filesystems, explicitly including ext4 and Btrfs.
Filesystem-specific optimizations must not become mandatory architectural
dependencies without owner approval.

## 4. State and Deployment model

A State corresponds conceptually to an OSTree stateroot: an independent OS
installation context with its own Deployments and its own persistent `var/`.

- Each State has exactly one independent `var/` area.
- Deployments belonging to the same State share that State's `var/`.
- Different States do not share `var/`.
- `var/` is not created separately per Deployment.
- A State may exist without any Deployment.
- Removing a State removes all Deployments belonging to it, subject to safe
  lifecycle and reference handling.
- State source/repository binding and cross-storage transfer details require
  explicit specification.

A Deployment is an independently identified managed instance that references an
Ostrya Commit. Multiple Deployments may reference the same Commit. Do not impose
a one-Deployment-per-Commit rule.

Each Deployment has a `deploy.toml` metadata file. Its final schema, identifier
encoding, path naming, versioning, and integrity model remain to be specified.
Metadata is expected to include a unique Deployment ID, Commit reference, OS
information derived from the Commit (including relevant os-release data), kernel
information, and other explicitly justified fields.

A Deployment's /etc state is independent of other Deployments. Each Deployment
has its own /etc upper data. The lower view is the image's `/usr/etc`. A new
Deployment receives a copy of the prior Deployment's /etc upper data during
Deployment creation, not during boot. The OverlayFS work directory is a State-level `.etc-work/` directory in
Physical Storage. The owner confirmed this placement to avoid using `/run`
as the workdir. It must be on the same filesystem as the selected Deployment's
`etc/` upper, and one State workdir must not be used by concurrent OverlayFS
mounts. Exact lifecycle, concurrency protection, and stale-work recovery
remain to be specified. The user chose copying rather than OSTree's
three-way etc merge. Copy correctness for overlay whiteouts, opaque directories,
xattrs, ACLs, ownership, labels, atomicity, and crash recovery must be analyzed;
do not assume ordinary file copying is sufficient.

Persistent user and system data belongs under the State's `var/` according to
the final FHS/UAPI-compatible mount layout. Exact handling of paths such as
`/home`, `/root`, and `/opt` must be specified rather than guessed.

## 5. Deployment lifecycle and protection

Ostrya-admin must manage Deployments in both offline and online contexts. It must
support creation and deletion regardless of whether the target system is currently
booted, subject to safety constraints.

The lifecycle includes upgrade, staging/preparation, activation for the next boot,
rollback selection, retention/pinning, and garbage collection. The exact semantics
should reuse relevant, verified libostree concepts where appropriate, adapted to
the Composefs and boot-artifact architecture.

The following must not be accidentally removed by GC while required by the booted
or otherwise protected Deployments:

- the booted Deployment and its metadata;
- the Commit and repository content needed by that Deployment;
- the Composefs image and all required references/attachments;
- Deployment-specific configuration, including its /etc data;
- State data and other resources required by the running system;
- the active boot entry and referenced UKI / PE Addon artifacts;
- boot configuration and metadata required to preserve a valid boot path.

The protection model must be reference-based and concurrency-safe. It must account
for in-progress transactions, retained rollback Deployments, explicitly pinned
Deployments, booted and next-boot selections, and recovery after interruption.
Do not reduce this to a vague instruction that GC "keeps the current version".

## 6. Boot artifacts

The owner's previously supplied Boot Artifact Architecture separates:

1. a Kernel Artifact Layer, with independently stored UKI artifacts;
2. an Initramfs Artifact Layer, with independently stored PE Addon artifacts;
3. a Deployment Boot Layer, with a BLS Type #1 entry associating a Deployment
   with the required boot artifacts.

Multiple Deployments may share Kernel and/or Initramfs artifacts. Each Deployment
selects one Kernel artifact and one Initramfs artifact in the baseline design.
Artifact identity, metadata, signatures, compatibility validation, BLS references,
and garbage collection must be specified precisely and checked against current
UAPI and actual bootloader/stub behavior.

Do not assume a particular systemd-boot implementation is mandatory. Do not
conflate UAPI requirements with project policy.

## 7. Architectural principles

- Composefs-native final root; do not model the system as an OSTree checkout.
- Reuse Ostrya repository APIs rather than duplicating repository internals.
- Preserve useful libostree lifecycle semantics where they fit, but verify their
  real behavior and adapt them consciously.
- Strict responsibility boundaries between repository, administration, bootup,
  and external bootloader.
- Offline and online administration share one coherent management model.
- Safe locking, transactions, interruption recovery, and reference-aware GC.
- Deployment preparation is distinct from next-boot activation.
- Switching Deployments requires reboot.
- UEFI-only support in the current architecture.
- Filesystem independence across the supported filesystem set.
- Explicitly document unknowns; no speculative implementation details.

## 8. Primary reference starting points

- Ostrya repository: https://github.com/growler/ostrya
- Ostrya 0.20.0 reference commit:
  https://github.com/growler/ostrya/commit/43fe5f7960e47e66d665738fbd5e8c69dc701d0e
- Ostrya documentation: https://growler.github.io/ostrya/
- libostree source: https://github.com/ostreedev/ostree
- libostree API documentation: https://ostreedev.github.io/ostree/
- UAPI Linux File System Hierarchy:
  https://uapi-group.org/specifications/specs/linux_file_system_hierarchy/
- UAPI Boot Loader Specification:
  https://uapi-group.org/specifications/specs/boot_loader_specification/
- UAPI Unified Kernel Image:
  https://uapi-group.org/specifications/specs/unified_kernel_image/
- Linux OverlayFS documentation:
  https://docs.kernel.org/filesystems/overlayfs.html

These are starting points, not proof that a particular claim has been verified.
Cite the exact upstream section, API, source file, or commit when documenting
specific behavior.
