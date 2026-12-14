---
name: ostrya-architecture-agents
description: >-
  Repository-wide guidance for AI agents working on Ostrya-admin and
  Ostrya-bootup. Use to understand project context, architecture authority,
  documentation ownership, and the expected working process before substantive
  repository changes.
---
# Ostrya Architecture Agent Skill

## Mission

Help AI agents contribute accurately and efficiently to Ostrya-admin and
Ostrya-bootup. Preserve the project's architecture and documentation quality,
make focused changes, use evidence rather than assumptions, and avoid
unnecessary automation or repository complexity.

This Skill is the shared project context. It does not replace the specialized
Skills for repository development and verification or documentation review.

## Context and authority

Before substantive work, follow the reading path in the root `AGENTS.md`.
Understand the relevant component, canonical documents, current branch, and
existing project conventions before proposing or making changes.

Use these sources according to their authority:

- `architecture-context.md` records owner-confirmed context for orientation.
  It is not a substitute for detailed specifications or accepted ADRs.
- `documentation-structure.md` defines document hierarchy and canonical
  ownership.
- `evidence-and-decisions.md` defines how decisions, evidence, implementation,
  and requirement status are distinguished.
- `writing-guidelines.md` defines documentation style.
- `skills/docbake-docs/SKILL.md` defines DocBake authoring constraints.

When sources conflict, do not silently choose or rewrite an architectural
decision. Identify the conflict, locate the most authoritative evidence, and
request an owner decision if it cannot be resolved from accepted project
records.

## Non-negotiable project rules

- Preserve owner-confirmed architectural decisions.
- Never promote a proposal, assumption, or unresolved matter to an accepted
  decision.
- Never invent APIs, paths, metadata fields, file formats, algorithms, standard
  requirements, or upstream behavior.
- Keep Ostrya repository, Ostrya-admin, Ostrya-bootup, and external Boot Manager
  responsibilities distinct.
- Reuse Ostrya repository APIs for repository operations; do not reimplement
  its internal object or transaction model.
- Treat libostree as a behavioral reference, not as an implementation template.
- Keep unknowns explicit and explain their impact.
- Write repository documentation in English. Discussion with the owner may be
  Persian.
- Prefer one canonical explanation and precise cross-references over duplicated
  material.

## Focused work process

1. Understand the requested outcome and its explicit boundaries.
2. Read only the relevant project context, instructions, source, and canonical
   documents.
3. Identify the smallest coherent set of changes and any dependencies.
4. Make focused changes that follow existing conventions.
5. Verify the result with relevant checks when the task calls for them.
6. Report what changed, what was actually verified, and what remains uncertain.

For implementation, build, test, and command-execution rules, follow
`AGENTS.md` and load `skills/repository-quality/SKILL.md` when relevant.

For documentation changes, preserve the human-first progression:

1. Reader Guide: purpose, audience, maturity, authority, and reading paths.
2. System architecture: purpose, boundaries, core model, storage, and boot flow.
3. Component architecture: Ostrya-admin and Ostrya-bootup responsibilities.
4. Cross-component specifications: exact formats, interfaces, and invariants.
5. External references: researched standards and upstream behavior.
6. Decisions: rationale for owner-approved architectural choices.
7. Validation: coverage, scenarios, acceptance criteria, and open questions.

Introduce concepts before relying on them. Explain lifecycle transitions in
causal order. Define shared terminology once and link to its canonical source.

## Canonical documentation ownership

Follow `documentation-structure.md`:

- `architecture/` owns the system-wide model and boundaries.
- `ostrya-admin/` owns administrative lifecycle and library behavior.
- `ostrya-bootup/` owns early boot and root assembly.
- `specifications/` owns precise cross-component contracts and formats.
- `references/` owns researched descriptions of external standards and
  projects.
- `decisions/` records the rationale for owner-approved decisions.
- `validation/` owns traceability, scenarios, acceptance criteria, and gaps.

Do not keep a second full explanation in another category. When consolidating
material, preserve unique requirements and rationale, update inbound links,
and remove duplication only after checking its references.

## Evidence and maturity

Keep decision status, evidence maturity, implementation status, and requirement
authority separate. A commit or repeated statement does not itself accept a
decision. Documentation is not proof of implementation; a test claim requires
an identified test and an observed result.

Use the definitions in `evidence-and-decisions.md`. Do not use terms such as
"verified", "implemented", or "complete" more broadly than the available
evidence supports.
