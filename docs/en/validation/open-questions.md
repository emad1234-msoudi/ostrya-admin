# Open Questions and Decision Register {#validation-open-questions-register}

## Purpose

This register tracks unresolved architecture and implementation questions. An
item is closed only when its required decision and evidence are recorded in the
canonical document or ADR. A proposal alone does not close an item.

## Decisions resolved by ADR-007

The following earlier questions are resolved at the architectural level:

- **OQ-002 — ESP/XBOOTLDR and $BOOT relationship:** resolved. XBOOTLDR is
  mandatory in Ostrya; it is the UAPI `$BOOT`, mounted at Physical Storage
  `boot/`, visible as `/sysroot/boot` during early boot and final `/boot` after
  root transition. ESP is separate at `/efi`.
- **OQ-030 — unknown/foreign BLS entries:** resolved at the ownership-policy
  level. GC uses the per-Sysroot XBOOTLDR `deployment.toml` inventory as its
  primary reference source, validates listed BLS entries, and preserves unknown
  or foreign entries unless ownership and safe removal are proven.
- **OQ-001 — Physical Storage path model:** partially resolved. Top-level
  hierarchy and XBOOTLDR mount relationship are fixed. Exact State/Deployment
  path grammar, metadata schemas, and migration behavior remain open.
- **OQ-014 — historical boot-success record:** superseded by ADR-009. Durable
  per-Deployment boot outcome is recorded in the owning State's
  `deployments.toml`; current Booted identity remains runtime evidence under
  `/run/ostrya/`. No separate XBOOTLDR success record is used.
- **OQ-011 — locking:** partially resolved. Sysroot and shared BootStore
  coordination scopes and acquisition order are specified; exact lock primitive
  and runtime coordinator behavior remain open.
- **OQ-012 — Bootup protection handoff:** partially resolved. Runtime identity
  is published after root transition; exact early-boot lease and handoff
  protocol remains open.

## Owner decisions incorporated in ADR-009

- The `/etc` upper is State-scoped and shared by all Deployments in that State.
- Deployment creation no longer copies an upper from a source Deployment.
- Deployment switches and Rollback change Root/Commit while preserving State
  `etc/` and `var/`.
- Durable Deployment outcomes are recorded in the State's `deployments.toml`;
  current Booted identity remains runtime evidence under `/run/ostrya/`.

## Resolved at the architectural level

- **OQ-006 — FHS persistent-path mapping:** the supported profile now defines
  `/home`, `/root`, `/opt`, `/srv`, `/usr/local`, and `/mnt` under the State's
  `var/`, with `/tmp` as the transient `/sysroot/tmp` exception. Runtime
  creation and image conformance remain validation work.

## Remaining open-question register

| ID     | Question                                                                                       | Impact                         | Priority | Required evidence / closure             |
| ------ | ---------------------------------------------------------------------------------------------- | ------------------------------ | -------- | --------------------------------------- |
| OQ-001 | Exact State/Deployment path grammar and full metadata hierarchy.                               | Persistent storage ABI         | Blocker  | Identity and metadata schema review     |
| OQ-003 | State and Deployment identifier grammar, encoding, reserved names, and safe path construction. | Metadata and filesystem safety | Blocker  | Identity specification and parser tests |
| OQ-004 | Complete per-Deployment `deploy.toml` schema and compatibility policy.                         | Boot-critical metadata         | Blocker  | Schema review and parser tests          |

| OQ-015 | Exact registry schema and update protocol for
Prepared/successful/incomplete outcomes. | Deployment lifecycle | High | State
registry and Admin/Bootup contract | | OQ-016 | Default, Pending, one-time
selection, and boot-attempt policy. | Activation and rollback | Blocker | Boot
Manager integration contract | | OQ-017 | Version-pinned Boot Manager support
for `linux`, `initrd`, and command-line behavior. | Boot interoperability |
Blocker | Conformance test | | OQ-018 | Visor support for the exact BLS profile
and selection interface. | Candidate loader compatibility | High | Source audit
and UEFI test | | OQ-019 | Authentication and integrity verification of separate
kernel and initramfs artifacts before execution. | Kernel/initramfs authenticity
| Blocker | Trust-chain design and reproducible pre-execution verification tests
| | OQ-020 | Trust anchor, key lifecycle/revocation, anti-rollback, and
measured-boot policy for the current raw-artifact profile; UKI-specific SBAT/PCR
integration is deferred. | Boot integrity | Blocker | Threat model and security
policy | | OQ-021 | Ostrya API/runtime baseline and verified repository
integration capabilities. | Rust integration | High | Pinned dependency and
integration tests | | OQ-022 | How Admin references protect Commits/images from
Ostrya pruning. | Repository data safety | Blocker | Verified Ostrya retention
API and prune tests | | OQ-023 | Deployment retention and pinning policy. |
Rollback and disk use | High | Owner policy decision | | OQ-024 | Public Rust
API and error hierarchy. | Library consumers | High | API design review | |
OQ-025 | Required privileges and Linux capabilities for each operation. |
Security boundary | High | Threat model and capability tests | | OQ-026 | Remote
verification, downgrade authorization, and anti-rollback policy. | Supply-chain
security | Blocker | Threat model and trust policy | | OQ-027 | State transfer
protocol and preservation of repository/boot references. | Migration safety |
Medium | Transfer design and interrupted-copy tests | | OQ-028 | Supported
filesystems beyond ext4 and Btrfs, if any. | Portability | Medium | Explicit
support matrix | | OQ-029 | Documented interface for persistent default and
one-time Boot Manager selection. | Bootloader independence | Blocker | Candidate
API review and conformance test | | OQ-031 | Sysroot UUID creation, clone,
restore, and replacement rules. | Shared XBOOTLDR ownership | High | Identity
lifecycle decision | | OQ-032 | Required BootStore set discovery and
synchronization for multi-disk roots. | Redundant boot and GC | Blocker |
Block-device discovery design and multi-disk tests | | OQ-033 | XBOOTLDR VFAT
crash-consistency and file/directory synchronization matrix. | Transaction
safety | Blocker | Power-loss and filesystem tests | | OQ-034 | Per-Sysroot
`deployment.toml` schema and integrity protection. | GC authority | Blocker |
Metadata schema and corruption tests |

## Known interoperability finding: Visor

The public Visor README describes direct UKI boot and BLS/OSTree deployment
discovery. Its public boot configuration example lists fields including title,
version, linux, efi, initrd, options, program, machine-id, architecture, and
sort-key. This is not sufficient to establish support for Ostrya's complete
conventional Type #1 `linux` + `initrd` profile, path rules, effective command
line, and selection interface.

Visor remains a possible future candidate, not a declared conformant Boot
Manager, until its parser and runtime behavior pass the exact project profile.

## Closure workflow

1. Assign an OQ identifier to each newly discovered blocker.
2. Identify the affected component and canonical document.
3. Gather primary standard, source, and test evidence.
4. Present project-specific choices to the owner.
5. Update the ADR when a choice constrains multiple components.
6. Update the specification and traceability matrix.
7. Add or update acceptance and failure scenarios.
8. Close the item only after the owner decision and required evidence exist.

The remaining items are not claimed closed by this architectural update.
