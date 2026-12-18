# ADS Documentation Structure and Reading Order

This file defines the documentation hierarchy, each category's authority, and
the intended human reading path. It describes the ADS organization, not runtime
architecture.

## 1. Purpose and audience

The repository is the maintained Architecture Design Specification (ADS) for
Ostrya-admin, Ostrya-bootup, and their shared contracts. It must serve human
engineers first while remaining precise enough for implementation and
AI-assisted work.

The ADS should be concise without omitting necessary reasoning, invariants,
interfaces, or unresolved decisions. Do not create documents merely to increase
the document count.

## 2. Reader progression

The compiled ADS must follow this order:

1. **Reader Guide** — what the ADS covers, who it serves, how mature it is,
   which sources are authoritative, and how to navigate it.
2. **System architecture** — project purpose, boundaries, system model, storage,
   State/Deployment model, boot architecture, security, and reliability.
3. **Ostrya-admin** — library identity, Sysroot and State management, Deployment
   lifecycle, runtime, transactions, boot resources, GC, recovery, and API.
4. **Ostrya-bootup** — the ordered path from initramfs through Deployment
   resolution, root assembly, data preparation, and root transition.
5. **Cross-component specifications** — normative storage, metadata, identity,
   boot, GC, and locking contracts.
6. **External references** — researched standards and upstream behavior that
   support the architecture.
7. **Architecture decisions** — ADRs explaining why material project decisions
   were made.
8. **Deferred proposals** — historical or future architecture options that are
   explicitly not part of the current accepted baseline.
9. **Validation** — requirement coverage, feature mapping, scenarios, acceptance
   criteria, and unresolved questions.

This progression is intentional: explain the system before its components,
explain component behavior before exact shared contracts, then show evidence,
decisions, and validation.

## 3. Target document tree

The target compiled hierarchy is:

```text
docs/en/
├── index.md
├── reader-guide.md
├── architecture/
│   ├── overview.md
│   ├── scope.md
│   ├── principles.md
│   ├── system-boundaries.md
│   ├── system-model.md
│   ├── physical-storage.md
│   ├── state-and-deployment-model.md
│   ├── boot-architecture.md
│   ├── boot-flow.md
│   ├── security-model.md
│   ├── reliability-and-recovery.md
│   └── terminology.md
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
│   ├── overview.md
│   ├── storage-layout.md
│   ├── deploy-toml.md
│   ├── deployment-identity.md
│   ├── boot-artifact-format.md
│   ├── bls-entry-format.md
│   ├── admin-bootup-contract.md
│   ├── gc-reference-model.md
│   └── lock-protocol.md
├── references/
│   ├── overview.md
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
│   └── adr-*.md
├── proposals/
│   └── *.md (deferred designs; not current requirements)
└── validation/
    ├── overview.md
    ├── requirements-matrix.md
    ├── feature-parity-matrix.md
    ├── boot-scenarios.md
    ├── failure-scenarios.md
    ├── acceptance-criteria.md
    └── open-questions.md
```

The tree is a target, not a license to create empty placeholders. Existing files
may be retained, merged, or moved only when their content and inbound references
have been reviewed. Add a document only when it has a distinct responsibility.

## 4. Authority and responsibility by category

### Reader Guide

Introduces the ADS, audience, maturity, authority model, and reading paths. It
points to the repository README and contribution guide rather than duplicating
them.

### `architecture/`

Explains the system-wide model and why its parts fit together: purpose, scope,
principles, boundaries, system model, physical storage, State/Deployment
concepts, boot architecture, security, reliability, and shared terminology. It
must not repeat detailed Admin or Bootup workflows, file schemas, or external
research.

### `ostrya-admin/`

Owns detailed library and administrative behavior: Sysroot, State and Deployment
lifecycle, upgrades, activation, rollback, runtime identity, locking,
transactions, BLS entries, boot artifacts, GC, recovery, and public API.

### `ostrya-bootup/`

Owns the ordered boot-time procedure from initramfs to the final root
transition. It describes inputs, validation, storage discovery, Deployment
resolution, repository/image resolution, mounts, `/etc` and `/var`, root
transition, and failure behavior.

### `specifications/`

Owns precise cross-component contracts and formats. Use normative language only
for owner-approved project requirements or verified external requirements.
Identify the source of each rule.

### `references/`

Owns research about external standards, libraries, and implementations. State
the version or commit examined, exact source location, what it establishes, what
it does not establish, and how the project uses it. Do not claim feature parity
without evidence.

### `decisions/`

Contains ADRs that record context, alternatives, owner-approved decisions,
consequences, and references. An ADR explains why; the relevant architecture or
specification document explains how the decision is reflected in the system.

### `proposals/`

Preserves technically developed alternatives or superseded design directions
that may be useful for historical context or future reconsideration. Every
proposal must state explicitly that it is not the current baseline, identify
its authority/status, link to the current accepted decision, and avoid implying
an implementation commitment. Do not duplicate the normative current contract
here.

### `validation/`

Tracks requirement coverage, feature mapping, boot/failure scenarios, acceptance
criteria, and open questions. A documented requirement or test plan is not proof
of implementation or a passing test.

## 5. Canonical-source and consolidation policy

Every substantive topic must have one canonical home. Other documents may state
only the context needed locally and link to that canonical source.

Apply these rules when reviewing overlap:

- Keep system-wide explanations in `architecture/`; move detailed Admin behavior
  to `ostrya-admin/`.
- Keep detailed boot execution in `ostrya-bootup/`; keep shared handoff
  contracts in `specifications/`.
- Keep external OSTree research in `references/libostree.md`, not in a parallel
  architecture summary.
- Keep GC's administrative algorithm in `ostrya-admin/garbage-collection.md` and
  its cross-component reference contract in
  `specifications/gc-reference-model.md`. These have distinct scopes and should
  cross-reference rather than duplicate one another.
- Keep locking behavior in `ostrya-admin/locking-and-transactions.md` and the
  precise shared lock contract in `specifications/lock-protocol.md`.
- Keep a high-level overview only when it gives readers orientation unavailable
  from the canonical detail. Do not repeat entire lifecycle or API sections.

Before removing an overlapping document, compare it section by section, preserve
unique requirements and rationale in the proper destination, update every
inbound link, and verify that no unique content is lost. The former parallel
architecture summaries for Admin lifecycle, Sysroot, locking, GC, runtime
status, and libostree have been consolidated into their canonical component or
reference documents. Do not recreate those parallel summaries. Add new material
to the canonical source and link to it from the system overview when needed.

## 6. Overview documents

The overview files for Specifications, References, and Validation are navigation
and orientation pages, not duplicate indexes of raw links. Each must briefly
explain:

- the purpose and authority of its category;
- how its documents relate to one another;
- which documents are normative, explanatory, or evidence-oriented;
- where a reader should go for a specific question.

The existing component overview documents serve the same purpose for Admin and
Bootup. The Architecture Overview introduces the system model and links to the
relevant system-wide topics.

## 7. DocBake index and heading hierarchy

`docs/en/index.md` is the single DocBake entry point. It owns front matter and
the ordered `:::include` tree; substantive content belongs in included files.

Use a top-level include heading (`#`) for each major reading section. Use
second-level include headings (`##`) for documents nested under that section.
This ensures that included files appear as siblings at the intended depth.
Create an overview page where a category needs a coherent parent section; do not
make the first arbitrary child document the parent of the remaining files.

Follow DocBake path resolution, heading shifts, stable anchors, and
relative-link rules exactly. Every cross-document link must resolve to an
existing file and anchor.

## 8. Development and review sequence

The documentation packages describe development history, not the reader's final
navigation order:

- Package 0 — documentation foundation and agent guidance.
- Package 1 — core system architecture.
- Package 2 — Ostrya-admin architecture.
- Package 3 — Ostrya-bootup architecture.
- Package 4 — cross-component specifications.
- Package 5 — validation and ADS finalization.

Packages 0–5 are present in the repository. This does not mean the ADS is final,
all open questions are resolved, or implementation has been validated.

For each authorized change set, define scope and dependencies, draft the
complete content, cross-check the whole affected reading path, present the
result for owner review, and commit only after explicit approval.
