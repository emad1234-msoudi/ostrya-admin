# Open Questions and Decision Register {#validation-open-questions-register}

## Purpose

This register indexes unresolved architecture and implementation questions
identified across Packages 0–5. "Blocker" means implementation must not guess.
"High" means the question materially affects interoperability, safety, or data
layout. "Medium" means refinement is needed before the relevant API or policy is
frozen.

An item is not closed merely because a proposal exists. Closure requires an
explicit owner decision and an update to the relevant specification or ADR.

## Open-question register

Table: Open questions {#validation-open-question-register-table}

| ID     | Question                                                                                                   | Impact                            | Priority | Required evidence / closure                    |
| ------ | ---------------------------------------------------------------------------------------------------------- | --------------------------------- | -------- | ---------------------------------------------- |
| OQ-001 | What is the complete canonical Physical Storage path tree below boot/, state/, and ostrya/repo/?           | Persistent storage ABI            | Blocker  | Owner approval of storage-layout revision      |
| OQ-002 | Where are ESP and optional XBOOTLDR mounted, and how do they relate to $BOOT?                              | Boot discovery and BLS placement  | Blocker  | UAPI mapping plus target Boot Manager tests    |
| OQ-003 | What is the final State and Deployment identifier grammar and path encoding?                               | Metadata and filesystem safety    | Blocker  | Identity specification and parser tests        |
| OQ-004 | What is the complete deploy.toml schema, versioning, unknown-key policy, and integrity model?              | Boot-critical metadata            | Blocker  | Schema review and compatibility policy         |
| OQ-005 | How is Physical Storage located from initramfs and represented on the kernel command line?                 | Boot availability                 | Blocker  | Kernel cmdline and discovery contract          |
| OQ-006 | What are exact mount mappings for /var, /home, /root, /opt, and related paths?                             | User data and FHS compatibility   | Blocker  | UAPI.9 review and OS image policy              |
| OQ-007 | What is the /sysroot mount topology and propagation policy after root transition?                          | Online Admin and recovery         | High     | Boot namespace design and tests                |
| OQ-008 | What is the safe algorithm for copying OverlayFS upper data, including whiteouts and opaque directories?   | Configuration integrity           | Blocker  | Kernel semantics, prototype, metadata tests    |
| OQ-009 | What is the atomic publication and crash-recovery protocol for Deployment metadata and etc upper?          | Data loss and partial publication | Blocker  | Transaction design and crash injection         |
| OQ-010 | Which durable transaction journal format and state machine are used?                                       | Multi-resource mutations          | Blocker  | Transaction specification and recovery tests   |
| OQ-011 | Which cross-process lock primitive, hierarchy, and canonical Sysroot identity are used?                    | GC/activation races               | Blocker  | Filesystem matrix and concurrency tests        |
| OQ-012 | How does Bootup hold a resource-protection lease through root transition and hand it to runtime detection? | GC safety during boot             | Blocker  | Boot lease protocol and crash tests            |
| OQ-013 | What evidence identifies the Booted Deployment after switch_root?                                          | Online Admin and GC               | Blocker  | Runtime identity design and negative tests     |
| OQ-014 | What is the durable boot-success record, who writes it, and who consumes it?                               | Recovery and pending policy       | High     | Admin/Bootup status contract                   |
| OQ-015 | What exactly makes a Deployment Prepared, and when is its BLS entry created?                               | Preparation and activation        | High     | Prepared-state contract                        |
| OQ-016 | How are Default, Pending, one-time selection, and boot-attempt policy represented without private config?  | Activation and rollback           | Blocker  | Boot Manager integration contract              |
| OQ-017 | Does selected Boot Manager support BLS Type #1 uki plus extra .addon.efi and intended cmdline behavior?    | Core boot interoperability        | Blocker  | Pinned-version conformance test                |
| OQ-018 | Does Visor support exact uki and extra fields required by this profile?                                    | Preferred loader compatibility    | High     | Source audit and real UEFI test                |
| OQ-019 | Which systemd-stub/EFI stub versions and Addon discovery mechanism are supported?                          | Addon loading and Secure Boot     | Blocker  | Pinned stub behavior and tests                 |
| OQ-020 | What signing trust roots, key custody/rotation/revocation, SBAT, and PCR policy apply to signed artifacts? | Boot integrity                    | Blocker  | Security policy and threat model                |
| OQ-021 | Which Ostrya APIs/features and runtime backend are selected for Admin and Bootup?                          | Rust integration                  | High     | Pin dependency and compile/integration tests   |
| OQ-022 | How are Admin references exposed to Ostrya pruning so repository GC preserves Commits and images?          | Repository data safety            | Blocker  | Verified Ostrya retention API and prune tests  |
| OQ-023 | What is exact retention/pinning policy for Deployments?                                                    | Rollback and disk use             | High     | Owner policy decision                          |
| OQ-024 | What is public Rust API and error hierarchy?                                                               | Library consumers                 | High     | API design review                              |
| OQ-025 | Which operations require root or specific Linux capabilities?                                              | Security boundary                 | High     | Threat model and capability tests              |
| OQ-026 | What trust policy governs remote verification, downgrade authorization, and anti-rollback?                 | Supply-chain security             | Blocker  | Threat model and trust policy                  |
| OQ-027 | What is State transfer protocol and how does it preserve repository and boot references?                   | Migration safety                  | Medium   | Transfer design and interrupted-copy tests     |
| OQ-028 | What supported filesystems exist beyond ext4 and Btrfs, if any?                                            | Portability                       | Medium   | Explicit support matrix                        |
| OQ-029 | What integration interface sets/queries persistent default and one-time boot without private config?       | Bootloader independence           | Blocker  | Candidate API review and interoperability test |
| OQ-030 | What is policy for unknown or non-project BLS entries during GC and repair?                                | Multi-boot safety                 | High     | Ownership and reconciliation policy            |

## Known interoperability finding: Visor

The public Visor README describes direct UKI boot and BLS/OSTree deployment
discovery. Its public boot configuration example lists supported BLS fields
including title, version, linux, efi, initrd, options, program, machine-id,
architecture, and sort-key. That example does not establish support for the UAPI
Type #1 uki key or extra PE Addon references.

Visor therefore remains a candidate, not a declared conformant Boot Manager,
until its parser implementation and runtime behavior pass the exact project
profile. Successful direct-UKI launch does not prove uki plus extra .addon.efi
interoperability.

## Closure workflow

1. Assign an OQ identifier to each newly discovered blocker.
2. Identify the affected component and normative document.
3. Gather primary standard, source, and test evidence.
4. Present project-specific choices to the owner.
5. Update the ADR when a choice constrains multiple components.
6. Update the specification and traceability matrix.
7. Add or update acceptance and failure scenarios.
8. Close the item only after the owner decision and required evidence exist.

No item in this initial register is claimed closed by Package 5.
