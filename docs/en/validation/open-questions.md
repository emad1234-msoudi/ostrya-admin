# Open Questions and Decision Register {#validation-open-questions-register}

## Purpose

This register tracks unresolved architecture and implementation questions. An
item is closed only when its required decision and evidence are recorded in the
canonical document or ADR. A proposal alone does not close an item.

## Decisions resolved by accepted architecture

The following questions are closed at the architectural level:

- **OQ-002 — ESP/XBOOTLDR and `$BOOT`:** XBOOTLDR is mandatory in Ostrya and is
  therefore the UAPI `$BOOT`. It is mounted at Physical Storage `boot/`, visible
  as `/sysroot/boot` during early boot and final `/boot` after root transition.
  ESP is separate at `/efi`.
- **OQ-006 — persistent FHS paths:** the supported profile maps `/home`,
  `/root`, `/opt`, `/srv`, `/usr/local`, and `/mnt` into the State's `var/`;
  `/tmp` maps to Physical Storage `/sysroot/tmp`. Commit `/var` is empty. This
  is an Ostrya profile informed by OSTree guidance, not an FHS mandate.
- **OQ-008 — per-Deployment `etc/` copy:** retired by ADR-009. No per-Deployment
  upper or copy-on-preparation workflow exists in the current architecture.
- **OQ-014 — separate XBOOTLDR boot-success record:** superseded. There is no
  separate `boot-success.toml` in the current model. Durable Deployment outcomes
  belong to the owning State's `deployments.toml`; current Booted identity is
  runtime evidence under `/run/ostrya/`.
- **OQ-015 — expanded lifecycle state machine:** retired as phrased. The
  architecture distinguishes high-level durable outcome facts, current Booted
  identity, and next-boot selection. It does not require a large internal state
  machine; outcome precedence/history semantics remain open under OQ-035.
- **OQ-023 — retention model:** configurable retention and explicit pinning are
  accepted. Only the default retention count remains open; mandatory protection
  roots always override the count.
- **OQ-030 — unknown/foreign BLS entries:** GC uses the per-Sysroot XBOOTLDR
  `deployment.toml` inventory as its primary reference source, validates listed
  entries, and preserves unknown or foreign entries unless ownership and safe
  removal are proven.
- **OQ-031 — Sysroot UUID lifecycle:** an independent clone receives a new
  Sysroot UUID; a snapshot restore of the same logical Sysroot preserves its
  UUID.

The following questions are partially resolved:

- **OQ-001 — Physical Storage hierarchy:** top-level hierarchy and XBOOTLDR
  mount relationship are fixed. Exact State/Deployment path grammar, metadata
  schemas, and migration behavior remain open.
- **OQ-011 — locking:** Sysroot and shared BootStore coordination scopes and
  acquisition order are specified; the exact lock primitive and runtime
  coordinator behavior remain open.
- **OQ-012 — Bootup protection handoff:** runtime identity is published after
  root transition; the early-boot lease and handoff protocol remain open.

## Owner decisions incorporated in ADR-009

- Each State owns one persistent `etc/` upper shared by its Deployments.
- Deployment creation does not copy an upper from a source Deployment.
- Deployment switches and Rollback change Root/Commit while preserving State
  `etc/` and `var/`.
- Durable Deployment outcomes are associated with the State registry; current
  Booted identity remains runtime evidence under `/run/ostrya/`.
- The State registry and XBOOTLDR boot-resource inventory are separate files
  with separate authorities.

## Remaining open-question register

| ID     | Question                                                                                                                   | Impact                            | Priority | Required evidence / closure                         |
| ------ | -------------------------------------------------------------------------------------------------------------------------- | --------------------------------- | -------- | --------------------------------------------------- |
| OQ-001 | Exact State/Deployment path grammar and complete metadata hierarchy.                                                       | Persistent storage ABI            | Blocker  | Identity and metadata schema review                 |
| OQ-003 | State and Deployment identifier grammar, encoding, reserved names, and safe path construction.                             | Metadata and filesystem safety    | Blocker  | Identity specification and parser tests             |
| OQ-004 | Complete per-Deployment `deploy.toml` schema and compatibility policy.                                                     | Boot-critical metadata            | Blocker  | Schema review and parser tests                      |
| OQ-005 | Physical Storage locator and kernel command-line representation.                                                           | Boot availability                 | Blocker  | Admin/Bootup input contract                         |
| OQ-007 | Complete mount propagation and soft-reboot lifecycle for `/sysroot` and `/boot`.                                           | Runtime management                | High     | Mount namespace design and integration tests        |
| OQ-009 | Atomic publication and crash recovery for Deployment metadata, State registry, and State data.                             | Data loss and partial publication | Blocker  | Transaction design and crash injection              |
| OQ-010 | Durable Admin transaction journal schema and recovery model.                                                               | Multi-resource mutations          | Blocker  | Transaction specification and recovery tests        |
| OQ-011 | Exact lock primitive, timeout/cancellation, and cross-process behavior.                                                    | GC/activation races               | Blocker  | Filesystem matrix and concurrency tests             |
| OQ-012 | Bootup protection lease lifetime and handoff to runtime protection.                                                        | GC safety during boot             | Blocker  | Lease protocol and crash tests                      |
| OQ-013 | Exact runtime evidence format and validation for the currently Booted Deployment.                                          | Online Admin and GC               | Blocker  | Runtime identity design and negative tests          |
| OQ-016 | Next-boot selection, optional one-time selection, and boot-attempt policy.                                                 | Activation and rollback           | Blocker  | Boot Manager integration contract                   |
| OQ-017 | Version-pinned Boot Manager support for `linux`, `initrd`, and command-line behavior.                                      | Boot interoperability             | Blocker  | Conformance test                                    |
| OQ-018 | Visor support for the exact BLS profile and selection interface.                                                           | Candidate loader compatibility    | High     | Source audit and UEFI test                          |
| OQ-019 | Integrity/authentication policy for separate Kernel and Initramfs artifacts before execution.                              | Kernel/initramfs authenticity     | High     | Bounded trust-chain design and verification tests   |
| OQ-020 | Whether trust-anchor lifecycle, revocation, anti-rollback, or measured-boot controls are required.                         | Boot integrity                    | Deferred | Revisit against a concrete threat/requirement       |
| OQ-021 | Ostrya API/runtime baseline and verified repository integration capabilities.                                              | Rust integration                  | High     | Pinned dependency and integration tests             |
| OQ-022 | How Admin references protect Commits/images from Ostrya pruning.                                                           | Repository data safety            | Blocker  | Verified Ostrya retention API and prune tests       |
| OQ-023 | Default count for the accepted configurable Deployment retention policy.                                                   | Rollback and disk use             | Medium   | Select a conservative default during implementation |
| OQ-024 | Public Rust API and error hierarchy.                                                                                       | Library consumers                 | High     | API design review                                   |
| OQ-025 | Required privileges and Linux capabilities for each operation.                                                             | Security boundary                 | High     | Threat model and capability tests                   |
| OQ-026 | Remote trust and intentional downgrade authorization policy.                                                               | Supply-chain security             | High     | Bounded repository trust policy                     |
| OQ-027 | State transfer protocol and preservation of repository/boot references.                                                    | Migration safety                  | Medium   | Transfer design and interrupted-copy tests          |
| OQ-028 | Supported filesystems beyond ext4 and Btrfs, if any.                                                                       | Portability                       | Medium   | Explicit support matrix                             |
| OQ-029 | Documented interface for persistent default and one-time Boot Manager selection.                                           | Bootloader independence           | Blocker  | Candidate API review and conformance test           |
| OQ-032 | Required BootStore set discovery and synchronization for multi-disk roots.                                                 | Redundant boot and GC             | Blocker  | Block-device discovery design and multi-disk tests  |
| OQ-033 | XBOOTLDR VFAT crash-consistency and file/directory synchronization matrix.                                                 | Transaction safety                | Blocker  | Power-loss and filesystem tests                     |
| OQ-034 | Per-Sysroot XBOOTLDR `deployment.toml` schema and integrity protection.                                                    | GC authority                      | Blocker  | Metadata schema and corruption tests                |
| OQ-035 | State `deployments.toml` schema, reader/validation semantics, outcome precedence/history, and boot-outcome writer/handoff. | Durable lifecycle record          | High     | Admin/Bootup contract and metadata schema           |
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

## Known interoperability finding: Visor

The public Visor README describes direct UKI boot and BLS/OSTree deployment
discovery. Its public boot configuration example lists fields including title,
version, linux, efi, initrd, options, program, machine-id, architecture, and
sort-key. This is not sufficient to establish support for Ostrya's complete
conventional Type #1 `linux` + `initrd` profile, path rules, effective command
line, and selection interface.

Visor remains a possible future candidate, not a declared conformant Boot
Manager, until its parser and runtime behavior pass the exact project profile.
