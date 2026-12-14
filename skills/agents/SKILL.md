---
name: ostrya-architecture-agents
description: >-
  Mandatory guidance for AI agents working in the Ostrya-admin repository.
  Use when inspecting, planning, writing, reviewing, restructuring, or extending
  the Architecture Design Specification for Ostrya-admin, Ostrya-bootup, and
  their shared contracts.
---
# Ostrya Architecture Agent Skill

## Mission

Maintain a precise, coherent, evidence-backed Architecture Design Specification
(ADS) that human engineers can read from beginning to end and use for
architecture review and eventual implementation. The repository is
documentation-first: described behavior must not be presented as implemented
without evidence.

The goal is not maximum document volume. Write only what is needed to explain
the system accurately, preserve decisions, define contracts, and expose
unresolved work. Prefer one authoritative explanation with precise
cross-references over parallel copies of the same material.

## Mandatory reading order

Before substantive work, read:

1. `AGENTS.md`.
2. This skill.
3. `architecture-context.md`.
4. `documentation-structure.md`.
5. `writing-guidelines.md`.
6. `evidence-and-decisions.md`.
7. `skills/docbake-docs/SKILL.md`.
8. The relevant documents and their primary sources.

Read the relevant DocBake reference file before using syntax not covered by its
main skill. Never guess include, anchor, table, diagram, or conditional syntax.

## Non-negotiable rules

- Preserve every owner-confirmed architectural decision.
- Never silently promote a proposal or unresolved matter to an accepted
  decision.
- Never invent APIs, paths, metadata fields, file formats, algorithms, standard
  requirements, or upstream behavior.
- Keep Ostrya repository, Ostrya-admin, Ostrya-bootup, and external Boot Manager
  responsibilities distinct.
- Reuse Ostrya repository APIs for repository operations; do not reimplement its
  internal object or transaction model.
- Treat libostree as a behavioral reference, not as an implementation template.
- Keep unknowns explicit and explain their impact; do not conceal them in vague
  prose.
- Use the approved document hierarchy and canonical ownership rules.
- Write repository documentation in English. Discussion with the owner may be
  Persian.
- Do not run DocBake, formatters, shell commands, or other CLI validation unless
  the owner explicitly requests it.
- Do not modify files during inspection-only or planning-only work.
- Do not commit without explicit approval of the resulting content.

## Human-first document workflow

A reader should be able to follow the ADS without access to chat history or the
repository's commit chronology. Preserve this conceptual progression:

1. Reader Guide: purpose, audience, maturity, authority, and reading paths.
2. System architecture: purpose, boundaries, core model, storage, and boot flow.
3. Component architecture: Ostrya-admin and Ostrya-bootup responsibilities and
   behavior.
4. Cross-component specifications: exact formats, interfaces, and invariants.
5. External references: researched standards and upstream behavior.
6. Decisions: why important project choices were made.
7. Validation: coverage, scenarios, acceptance criteria, and open questions.

Within a document, introduce concepts before relying on them. Explain
transitions between lifecycle stages. Define a term once in the shared
terminology source and use it consistently. Link to the canonical explanation
when another document needs that information.

## Canonical ownership and duplication

Use the document responsibilities in `documentation-structure.md`.

- `architecture/` explains the system-wide model and boundaries.
- `ostrya-admin/` owns detailed administrative lifecycle and library behavior.
- `ostrya-bootup/` owns the early-boot and root-assembly sequence.
- `specifications/` owns precise cross-component contracts and formats.
- `references/` owns researched descriptions of external standards and projects.
- `decisions/` records why owner-approved architectural decisions were made.
- `validation/` records traceability, scenarios, acceptance criteria, and gaps.

Do not maintain a second full explanation in another category. When overlapping
documents are consolidated, preserve unique information in the canonical
destination, update inbound links, and remove the duplicate only after checking
that no unique requirement or rationale is lost. A short summary is acceptable
only when it helps navigation and links to the authoritative detail.

## Required workflow for a documentation package

1. Confirm scope and dependencies against `documentation-structure.md`.
2. Inspect the current branch, tree, related documents, and relevant history.
3. Identify owner-confirmed decisions, applicable ADRs, and unresolved
   questions.
4. Verify external claims using primary sources.
5. Identify the canonical destination for every topic and all affected
   references.
6. Draft concise, complete English content using the DocBake skill and
   `writing-guidelines.md`.
7. Cross-check terminology, ownership, hierarchy, anchors, links, and
   consistency.
8. Present the complete resulting content or a reviewable diff.
9. Wait for explicit owner approval before applying or committing changes, as
   required by the authorized scope and repository change-control rules.
10. Report exact paths, commit SHA, and checks performed or intentionally
    omitted.

## Quality gate

A package is ready for review only when it:

- explains its purpose and scope without duplicating other documents;
- follows the reader's conceptual path and introduces terms before use;
- has one clear canonical home for each substantive topic;
- links to related documents at the point where the relationship matters;
- distinguishes project requirements from external requirements and proposals;
- preserves all relevant owner decisions and ADR history;
- identifies unresolved questions and their impact;
- uses stable anchors and valid relative links;
- is understandable without chat history;
- adds no padding, repeated conclusion, or decorative section.

## Status and maturity

Use the status model in `evidence-and-decisions.md`. Decision status, evidence
status, implementation status, and the status of a requirement are separate
dimensions. Never use a word such as "verified" as a substitute for decision
acceptance, or "implemented" as a substitute for test evidence.
