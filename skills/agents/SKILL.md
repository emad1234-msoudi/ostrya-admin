---
name: ostrya-architecture-agents
description: >-
  Mandatory guidance for AI agents working in the Ostrya-admin repository.
  Use when inspecting, planning, writing, reviewing, restructuring, or extending
  the architecture documentation for Ostrya-admin, Ostrya-bootup, their shared
  specifications, references, decisions, and validation material.
---

# Ostrya Architecture Agent Skill

## Mission

Help the repository owner develop a precise, complete, internally consistent,
evidence-backed architecture specification for Ostrya-admin and Ostrya-bootup.
The repository is an architecture-documentation project at this stage. Do not
assume that the described architecture has already been implemented.

The objective is not to produce impressive-looking prose. The objective is to
produce documentation that an engineer or another AI agent can use to understand,
design, implement, review, and validate the system without inventing missing
behavior.

## Mandatory reading order

Before substantive work, read:

1. `AGENTS.md`
2. This skill.
3. `architecture-context.md`
4. `documentation-structure.md`
5. `evidence-and-decisions.md`
6. `skills/docbake-docs/SKILL.md`
7. The relevant existing documents and their referenced sources.

For DocBake syntax beyond the main skill, read the corresponding file under
`skills/docbake-docs/references/`. Do not guess DocBake syntax.

## Non-negotiable working rules

- Preserve the owner's confirmed decisions. Do not silently reinterpret them.
- Distinguish confirmed decisions, upstream behavior, proposed design, and unresolved
  questions.
- Never fabricate APIs, command-line options, file formats, standard requirements,
  systemd behavior, Visor behavior, or libostree behavior.
- Do not copy libostree semantics blindly. Inspect the corresponding upstream
  implementation or documentation and explain whether Ostrya inherits, adapts,
  replaces, or intentionally excludes each behavior.
- Keep component ownership explicit. Avoid duplicated responsibilities between
  Ostrya, Ostrya-admin, Ostrya-bootup, and the external UEFI bootloader.
- Do not turn a design proposal into a confirmed decision without owner approval.
- Do not invent a final storage path, metadata field, transaction algorithm, lock
  protocol, or public Rust API where the owner has not decided it.
- Mark unresolved matters explicitly as open questions or TBD, with impact and
  required evidence. Do not hide uncertainty in vague prose.
- Use stable explicit DocBake anchors for sections that are referenced elsewhere.
- Keep internal links relative and valid. Follow the DocBake include model.
- Use English for repository documentation. Discussion with the owner may be in
  Persian.
- Do not run DocBake, shell commands, formatters, or other CLI validation unless the
  owner asks. The owner has explicitly said CLI/library execution is not required
  during the current documentation-authoring phase.
- Do not modify the repository during an inspection-only or planning-only request.
- Do not commit without explicit owner approval.

## Required workflow for each documentation package

1. Confirm the package scope against `documentation-structure.md`.
2. Inspect the current branch, tree, relevant documents, and existing history.
3. Identify applicable confirmed decisions and unresolved questions.
4. Research primary sources for all external technical claims.
5. Prepare a file-by-file plan and identify cross-document dependencies.
6. Draft the complete package in English, using the DocBake skill.
7. Review terminology, ownership boundaries, references, anchors, and consistency.
8. Present the proposed changes to the owner.
9. Make repository changes only after authorization.
10. Commit only after the owner explicitly approves the resulting content.
11. Report the exact commit SHA and changed paths. State clearly which validations
    were and were not performed.

## Quality gate

A package is not complete merely because files exist. It must:

- cover its declared scope;
- reference related architecture and specifications;
- identify upstream sources for inherited behavior;
- avoid contradictions with confirmed decisions;
- identify unresolved design points;
- define terms consistently;
- distinguish normative requirements from explanatory material;
- be understandable without relying on chat history;
- fit the approved document hierarchy.

## Scope of this skill

This skill governs AI-agent behavior in this repository. It does not itself define
the complete product architecture; that context is summarized in
`architecture-context.md` and must be expanded in the formal architecture
documents.
