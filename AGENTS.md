# Repository Instructions for AI Agents

This repository maintains the Architecture Design Specification (ADS) for
Ostrya-admin, Ostrya-bootup, and their shared contracts. Read the agent skills
before making substantive documentation changes.

## Required reading

1. `skills/agents/SKILL.md` — mandatory workflow and quality rules.
2. `skills/agents/architecture-context.md` — owner-confirmed project context.
3. `skills/agents/documentation-structure.md` — document hierarchy and canonical
   ownership.
4. `skills/agents/writing-guidelines.md` — human-readable technical writing
   rules.
5. `skills/agents/evidence-and-decisions.md` — evidence, uncertainty, and ADR
   rules.
6. `skills/docbake-docs/SKILL.md` — DocBake syntax and authoring constraints.
7. The relevant documents and primary sources for the task.

## Change control

Do not restructure, rewrite, add, delete, or move architecture documentation
unless the repository owner explicitly authorizes that work. An inspection,
review, or plan request alone is not authorization.

For an authorized documentation package:

1. State its scope, dependencies, and affected files.
2. Draft and cross-check the complete changes.
3. Present the resulting content or a precise reviewable diff to the owner.
4. Wait for explicit approval of the applied content before committing.
5. Commit only the approved scope, in a small and clearly named commit.

An explicit request to perform a specific repository operation authorizes that
operation within its stated scope. Do not extend it to unrelated documentation
changes.

Never claim a change, commit, source inspection, build, or test that did not
occur. Do not run DocBake or other CLI validation unless the owner explicitly
requests it. Static inspection of links, anchors, hierarchy, and consistency is
permitted.

## Source of truth and maturity

The owner's explicit decisions, preserved in
`skills/agents/architecture-context.md`, take precedence over assumptions in
existing drafts. Verify external standards and upstream behavior against primary
sources.

The repository contains documentation packages 0–5, but their presence does not
make the complete ADS final, implementation-complete, or runtime-validated. The
ADS remains a developing architecture specification. Treat each ADR according to
its recorded status; do not infer acceptance from prose or commit history.

Do not imply that documented behavior is implemented unless implementation
evidence is present. Distinguish project decisions, normative requirements,
upstream facts, proposals, and unresolved matters.
