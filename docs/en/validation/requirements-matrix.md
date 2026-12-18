# Requirements Traceability Matrix {#requirements-traceability}

## Purpose and status

**Status: Validation baseline; not implementation evidence.**

This matrix traces requirements established by Packages 0–4 to their owners,
architecture documents, normative specifications, and future acceptance
evidence. "Covered" means the documentation states a requirement. It does not
mean code or runtime tests exist.

Status meanings:

- **Covered:** a clear requirement and owner are documented.
- **Partial:** the concept is documented, but a contract or decision remains
  open.
- **Open:** the requirement is not sufficiently specified.
- **N/A:** the requirement is outside the component's responsibility.

## System and component requirements

Table: System-level traceability {#system-requirements}

| ID      | Requirement                                                                            | Owner           | Primary documentation                                                           | Status  |
| ------- | -------------------------------------------------------------------------------------- | --------------- | ------------------------------------------------------------------------------- | ------- |
| SYS-001 | Composefs image is the final immutable root; no OSTree checkout model                  | Bootup / Ostrya | architecture/boot-architecture.md; specifications/admin-bootup-contract.md      | Covered |
| SYS-002 | Ostrya owns repository objects, commits, and repository GC                             | Ostrya          | architecture/system-boundaries.md; references/ostrya-library.md                 | Covered |
| SYS-003 | One OstryaAdmin instance manages one Sysroot                                           | Admin           | ostrya-admin/sysroot-management.md                                              | Covered |
| SYS-004 | Admin supports online and offline Sysroot management                                   | Admin           | ostrya-admin/sysroot-management.md                                              | Partial |
| SYS-005 | Bootup owns early boot through final root transition                                   | Bootup          | ostrya-bootup/overview.md; specifications/admin-bootup-contract.md              | Covered |
| SYS-006 | Admin and Bootup do not install or internally configure the external Boot Manager      | Admin / Bootup  | architecture/system-boundaries.md; ADR-005                                      | Covered |
| SYS-007 | Admin manages project BLS entries and conventional Kernel/Initramfs artifact lifecycle | Admin           | ostrya-admin/boot-entry-management.md; ostrya-admin/boot-artifact-management.md | Partial |
| SYS-008 | Current supported firmware scope is UEFI only                                          | System          | architecture/boot-architecture.md                                               | Covered |
| SYS-009 | Storage must not require Btrfs-only semantics; ext4 and Btrfs are targets              | System          | architecture/physical-storage.md; specifications/storage-layout.md              | Partial |
| SYS-010 | Unknown behavior remains explicitly unresolved, not inferred                           | All             | skills/agents/evidence-and-decisions.md                                         | Covered |

## Storage, State, and Deployment requirements

Table: Storage and lifecycle traceability {#storage-requirements}

| ID      | Requirement                                                                                     | Owner          | Primary documentation                                                   | Status  |
| ------- | ----------------------------------------------------------------------------------------------- | -------------- | ----------------------------------------------------------------------- | ------- |
| STO-001 | Physical Storage top-level model contains boot/, tmp/, state/, and ostrya/repo/                 | Admin          | architecture/physical-storage.md; specifications/storage-layout.md      | Covered |
| STO-002 | Physical Storage is distinct from the Composefs runtime root                                    | System         | architecture/physical-storage.md                                        | Covered |
| STO-003 | Runtime /sysroot is not a literal top-level on-disk directory                                   | Bootup         | architecture/physical-storage.md; ostrya-bootup/storage-discovery.md    | Covered |
| STO-004 | Each State owns one independent var/ and one persistent etc/ upper shared by its Deployments    | Admin / Bootup | architecture/state-and-deployment-model.md; ADR-002                     | Covered |
| STO-005 | State may exist with zero Deployments                                                           | Admin          | ostrya-admin/state-management.md                                        | Covered |
| STO-006 | Deployment identity is independent of Commit checksum; several Deployments may share one Commit | Admin          | specifications/deployment-identity.md; ADR-003                          | Covered |
| STO-007 | Each State owns one persistent etc upper shared by its Deployments                              | Admin / Bootup | architecture/state-and-deployment-model.md; ADR-009                     | Covered |
| STO-008 | Deployment creation reuses State etc; switches and Rollback preserve it; no three-way merge     | Admin / Bootup | architecture/state-and-deployment-model.md; ADR-009                     | Covered |
| STO-009 | State etc upper and .etc-work form the active OverlayFS pair on one filesystem                  | Bootup / Admin | ostrya-bootup/etc-and-var.md; specifications/storage-layout.md          | Covered |
| STO-010 | OverlayFS upperdir and workdir are on the same filesystem                                       | Bootup / Admin | references/overlayfs.md                                                 | Covered |
| STO-011 | Supported OS profile defines complete FHS persistent-path mapping into State var                | Bootup         | specifications/storage-layout.md; references/libostree.md               | Covered |
| STO-012 | Exact directory naming, ID grammar, and complete storage ABI are fixed                          | Admin          | specifications/storage-layout.md; specifications/deployment-identity.md | Open    |
| STO-013 | State deployments.toml records Deployment membership and durable boot outcomes                  | Admin / Bootup | ostrya-admin/state-management.md; ADR-009; OQ-035                        | Partial |
| STO-014 | Independent Sysroot clones receive a new UUID; same-Sysroot snapshot restores preserve it         | Admin          | architecture/physical-storage.md; specifications/storage-layout.md      | Covered |

## Deployment, boot, and safety requirements

Table: Lifecycle and boot traceability {#lifecycle-requirements}

| ID      | Requirement                                                                            | Owner          | Primary documentation                                                           | Status  |
| ------- | -------------------------------------------------------------------------------------- | -------------- | ------------------------------------------------------------------------------- | ------- |
| LIF-001 | Deployment preparation is distinct from activation                                     | Admin          | ostrya-admin/activation-and-rollback.md                                         | Covered |
| LIF-002 | Preparing a Deployment does not change next-boot selection                             | Admin          | specifications/admin-bootup-contract.md                                         | Covered |
| LIF-003 | Switching Deployment requires reboot; no in-place root replacement                     | Admin / Bootup | architecture/overview.md; ostrya-admin/activation-and-rollback.md               | Covered |
| LIF-004 | Rollback selects a retained Deployment for a later boot                                | Admin          | ostrya-admin/activation-and-rollback.md                                         | Covered |
| LIF-005 | Booted, next-boot, Pending, Prepared, Retained, and Pinned are not conflated           | Admin          | architecture/terminology.md; specifications/gc-reference-model.md               | Partial |
| LIF-006 | Bootup resolves exactly one selected Deployment and never silently substitutes another | Bootup         | specifications/admin-bootup-contract.md; ostrya-bootup/deployment-resolution.md | Covered |
| LIF-007 | Boot success is root assembly plus root transition, not later service health           | Bootup         | ostrya-bootup/boot-result-and-errors.md                                         | Covered |
| LIF-008 | GC protects Booted, next-boot, retained, pinned, transactional, and recovery roots     | Admin / Ostrya | specifications/gc-reference-model.md                                            | Partial |
| LIF-009 | Repository object lifetime is managed through Ostrya APIs                              | Ostrya / Admin | references/ostrya-library.md; specifications/gc-reference-model.md              | Partial |
| LIF-010 | Cross-process coordination protects concurrent Sysroot mutation and GC                 | Admin          | specifications/lock-protocol.md                                                 | Partial |
| LIF-011 | Interrupted operations are recoverable and idempotent where possible                   | Admin          | ostrya-admin/recovery.md; architecture/reliability-and-recovery.md              | Partial |
| LIF-012 | Boot entries and artifacts are durable before activation can reference them            | Admin          | ostrya-admin/boot-artifact-management.md; specifications/bls-entry-format.md    | Partial |

## Standards and interoperability requirements

Table: Standards traceability {#standards-requirements}

| ID      | Requirement                                                                                  | Evidence                         | Status  |
| ------- | -------------------------------------------------------------------------------------------- | -------------------------------- | ------- |
| STD-001 | Type #1 entries live under $BOOT/loader/entries/ as .conf files                              | UAPI.1                           | Covered |
| STD-002 | UAPI.1 `uki` key applies UKI semantics (not used by current Ostrya baseline)                 | UAPI.1                           | Covered |
| STD-003 | UAPI.1 `extra` recognizes `.addon.efi` for entries using `uki`/`uki-url` (deferred)          | UAPI.1                           | Covered |
| STD-004 | UAPI.5 defines the UKI `.linux` and PE Addon section requirements (deferred profile)         | UAPI.5                           | Covered |
| STD-005 | UAPI.5 defines recognized PE Addon resource sections, including `.initrd`                    | UAPI.5                           | Covered |
| STD-006 | Former UKI/Addon profile excluded `.uname`; no longer current baseline                       | ADR-004 historical record        | N/A     |
| STD-007 | /run is runtime data; /var is persistent variable system data                                | UAPI.9                           | Covered |
| STD-008 | OverlayFS workdir is on same filesystem as upperdir                                          | Linux OverlayFS documentation    | Covered |
| STD-009 | Selected Boot Manager supports the current conventional linux + initrd profile               | Conformance test                 | Open    |
| STD-010 | Visor supports required BLS fields and effective cmdline contract                            | Pinned source/version test       | Open    |
| STD-011 | XBOOTLDR is mandatory in Ostrya and is the UAPI $BOOT filesystem                             | ADR-007; UAPI.1                  | Covered |
| STD-012 | ESP/XBOOTLDR are shared by all OS installations on one GPT disk                              | UAPI.1; UAPI.2                   | Covered |
| STD-013 | Each Sysroot owns a UUID-scoped namespace and per-Sysroot boot inventory                     | ADR-007; Storage Layout          | Covered |
| STD-014 | Current Booted identity is runtime evidence, not a persistent booted flag                    | Bootup contract; GC model        | Covered |
| STD-015 | Offline preparation stages artifacts outside the unmounted boot/ mount point                 | Storage Layout                   | Covered |
| STD-016 | Boot artifacts and inventory publish before BLS; BLS is published last                       | Storage Layout; Lock Protocol    | Covered |
| STD-017 | Multi-disk GC computes the union of references across all required BootStores                | GC Reference Model               | Covered |
| STD-018 | On UEFI, BLS `linux` references an EFI PE kernel image; separate `initrd` does not imply UKI | UAPI.1; BLS/Boot Artifact Format | Covered |

## Validation evidence policy

No requirement is marked **Implemented** or **Tested** here. The repository
currently describes an architecture and specifications; it does not contain the
implementation evidence required for those claims.

Each implementation release must attach test results, target versions,
hardware/VM configuration, and the exact source commit under test. A
documentation review is not a passing runtime test.

## Exit conditions

The ADS is documentation-complete only when each mandatory requirement has
either a stable normative contract or an explicit owner-approved implementation
blocker with an evidence plan. The ADS is not implementation-validated until the
acceptance suite has actually run on the declared platform matrix.
