# Approved Documentation Structure and Development Plan

This file records the owner's approved taxonomy for developing the architecture
documentation. It describes how documentation is organized and authored; it is
not itself the product's runtime architecture.

## 1. Purpose

The repository is intended to become the complete, coherent, maintainable
Architecture Design Specification (ADS) for Ostrya-admin and Ostrya-bootup. The
documents must be usable by human engineers and AI agents as a reliable basis for
architecture review and eventual implementation.

The hierarchy separates system architecture, component architecture, normative
specifications, external references, decisions, and validation. Do not collapse
these areas into one large architecture directory.

## 2. Approved top-level taxonomy

The target documentation tree is:

```text
docs/
└── en/
    ├── index.md
    ├── architecture/
    │   ├── overview.md
    │   ├── system-boundaries.md
    │   ├── system-model.md
    │   ├── physical-storage.md
    │   ├── boot-architecture.md
    │   ├── state-and-deployment-model.md
    │   ├── security-model.md
    │   └── reliability-and-recovery.md
    ├── ostrya-admin/
    │   ├── overview.md
    │   ├── sysroot-management.md
    │   ├── state-management.md
    │   ├── deployment-management.md
    │   ├── upgrade-management.md
    │   ├── activation-and-rollback.md
    │   ├── runtime-management.md
    │   ├── locking-and-transactions.md
    │   ├── boot-entry-management.md
    │   ├── boot-artifact-management.md
    │   ├── garbage-collection.md
    │   ├── recovery.md
    │   └── public-api.md
    ├── ostrya-bootup/
    │   ├── overview.md
    │   ├── boot-flow.md
    │   ├── storage-discovery.md
    │   ├── deployment-resolution.md
    │   ├── commit-and-image-resolution.md
    │   ├── composefs-root-assembly.md
    │   ├── etc-and-var.md
    │   ├── switch-root.md
    │   └── boot-result-and-errors.md
    ├── specifications/
    │   ├── storage-layout.md
    │   ├── deploy-toml.md
    │   ├── deployment-identity.md
    │   ├── boot-artifact-format.md
    │   ├── bls-entry-format.md
    │   ├── admin-bootup-contract.md
    │   ├── gc-reference-model.md
    │   └── lock-protocol.md
    ├── references/
    │   ├── libostree.md
    │   ├── ostrya-library.md
    │   ├── uapi-filesystem-hierarchy.md
    │   ├── uapi-boot-loader-specification.md
    │   ├── uapi-uki.md
    │   ├── composefs.md
    │   ├── overlayfs.md
    │   ├── linux-boot-process.md
    │   └── visor.md
    ├── decisions/
    │   ├── index.md
    │   ├── adr-001-physical-storage-model.md
    │   ├── adr-002-state-and-var-model.md
    │   ├── adr-003-deployment-identity.md
    │   ├── adr-004-boot-artifact-architecture.md
    │   ├── adr-005-bootloader-independence.md
    │   └── adr-006-etc-management.md
    └── validation/
        ├── requirements-matrix.md
        ├── feature-parity-matrix.md
        ├── boot-scenarios.md
        ├── failure-scenarios.md
        ├── acceptance-criteria.md
        └── open-questions.md
```

The root `index.md` is the DocBake document entry point. It must assemble the
intended document through `:::include` directives. Include paths and heading
levels must follow the DocBake skill.

The exact file list may be extended when a real content need is demonstrated.
Do not create empty placeholder documents merely to make the tree look complete.
Do not rename or add top-level categories without owner approval.

## 3. Responsibilities of each documentation area

### architecture/

Explains the system-wide model and the reasons for it: components, boundaries,
physical and logical storage, boot architecture, State/Deployment concepts,
security assumptions, and reliability principles. It should not become the
place for every component detail or every file-format definition.

### ostrya-admin/

Defines the architecture and behavior of the Ostrya-admin library: Sysroot
lifecycle, State and Deployment management, upgrade, activation, rollback,
runtime detection, locking, transactions, boot-entry/artifact management, GC,
recovery, and public API design.

### ostrya-bootup/

Defines the complete boot and root-assembly process, from initramfs through
switch_root. It describes responsibilities, ordering, required inputs, validation,
mount topology, failure handling, and the contract with Ostrya-admin.

### specifications/

Contains precise, normative contracts and formats shared across components:
on-disk layout, metadata schemas, identities, boot artifacts, BLS entry profile,
Admin/Bootup handoff, GC reference model, and lock protocol.

A specification must identify whether a rule comes from an external standard or
is a project-specific requirement.

### references/

Contains researched explanations of external projects and standards. It should
identify the relevant version, exact source locations, APIs, sections, and
limitations. A reference document is not a place to claim that Ostrya adopts
every behavior of the referenced project.

### decisions/

Contains durable Architecture Decision Records (ADRs). Each ADR should state
context, decision, status, consequences, alternatives, and references. An ADR
records a decision; it does not replace the detailed specification implementing
that decision.

### validation/

Contains traceability and completeness material: requirements coverage, libostree
feature parity, boot and failure scenarios, acceptance criteria, and unresolved
questions. Validation documents should make omissions visible rather than hide
them.

## 4. Development packages

Develop the documentation in the following order. A package is a reviewable
delivery unit; it is not permission to skip research or merge unresolved content
into normative claims.

### Package 0 — Documentation Foundation

Establishes repository purpose, contribution policy, DocBake entry point, general
architecture-documentation conventions, terminology policy, and agent guidance.
Package 0 is the documentation baseline, not the complete product architecture.

### Package 1 — Core System Architecture

Defines the system-wide architecture: component boundaries, system model,
Physical Storage and Sysroot concepts, State and Deployment model, UEFI boot
architecture, and the high-level boot/root-assembly flow. It should establish
the shared vocabulary needed by later component documents.

### Package 2 — Ostrya-admin Architecture

Defines the Ostrya-admin library in depth: Sysroot management, online/offline
contexts, State and Deployment lifecycle, upgrade, staging/preparation,
next-boot activation, rollback, runtime and booted-Deployment detection,
locking, transactions, BLS and artifact management, reference-aware GC,
recovery, and public API architecture. Compare relevant capabilities with
libostree systematically.

### Package 3 — Ostrya-bootup Architecture

Defines the complete boot and root-assembly process from initramfs to
switch_root, including storage discovery, Deployment resolution, repository and
Composefs image resolution, /etc and /var preparation, root transition,
success criteria, and failure behavior.

### Package 4 — Specifications

Defines precise metadata formats, identifiers, storage contracts, Boot Artifact
formats, BLS profile, Admin/Bootup interfaces, lock protocol, GC reference model,
and other cross-component contracts. The actual scope must follow the dependencies
and decisions established in Packages 1–3.

### Package 5 — Validation and ADS Finalization

Checks requirements coverage, libostree feature parity, standards compatibility,
component-boundary consistency, boot scenarios, failure scenarios, acceptance
criteria, and unresolved questions. Resolve contradictions and omissions before
calling the ADS complete.

## 5. Package review and change control

For every package:

1. Present the intended scope and file list.
2. Research and draft the complete content.
3. Cross-check references and consistency with previously approved documents.
4. Present the proposed changes for owner review.
5. Wait for explicit approval before applying changes to the repository.
6. Commit only after explicit approval of the applied content.

A request to prepare or discuss a package is not, by itself, approval to commit it.
If the owner asks for a specific authorized repository operation, stay within that
scope.

## 6. Document maturity and status

Use explicit maturity labels where useful, such as:

- **Confirmed decision** — explicitly approved by the owner.
- **Normative project requirement** — approved rule that implementations must obey.
- **Upstream requirement/behavior** — verified in a cited standard or upstream
  implementation.
- **Proposed design** — recommendation awaiting owner approval.
- **Open question** — unresolved issue with an identified impact.
- **TBD** — information not yet established.

Do not label a proposal as normative. Do not treat an old draft as approved merely
because it was committed earlier.

## 7. DocBake integration

The existing `skills/docbake-docs/SKILL.md` is the authoritative authoring guide
for this repository. The root `docs/en/index.md` must contain the document
front matter and include tree. Included files should use relative links, stable
explicit anchors, and the formatting rules described by the skill.

Do not invent alternate include syntax. Do not use raw HTML. Add captions and
stable IDs to cross-referenced tables, figures, and listings as required by
DocBake. Read the relevant DocBake reference files before using advanced tables
or diagrams.
