# Repository Instructions for AI Agents

This repository contains the evolving, authoritative architecture documentation for
Ostrya-admin and Ostrya-bootup. Read this file and the agent guidance under
`skills/agents/` before proposing or editing repository content.

## Required reading

1. `skills/agents/SKILL.md` — mandatory agent skill and operating rules.
2. `skills/agents/architecture-context.md` — project purpose, boundaries, and
   confirmed architectural decisions.
3. `skills/agents/documentation-structure.md` — the approved documentation
   taxonomy and package-development sequence.
4. `skills/agents/evidence-and-decisions.md` — evidence, references, uncertainty,
   and decision-recording rules.
5. `skills/docbake-docs/SKILL.md` — mandatory DocBake authoring rules for all
   documentation files, plus its relevant reference files.

## Change-control rule

Do not restructure, rewrite, add, delete, or move architecture documentation unless
the repository owner explicitly authorizes that work. A request to inspect, plan, or
review is not authorization to modify files.

The current authorized task is to establish persistent AI-agent guidance. The
existing architecture documentation has not yet been approved as a correct final
Package 0 or Package 1 and must not be silently treated as authoritative merely
because it exists in the repository.

When authorized to edit documentation, work in small reviewable packages. Present
the proposed content and file changes for owner review. Commit only after explicit
approval. Never claim a commit, validation, test, or source inspection that did not
actually occur.

## Source of truth

The owner's explicit decisions in the project conversation, as captured in
`skills/agents/architecture-context.md`, take precedence over assumptions in
existing drafts. Standards and upstream project behavior must be verified against
their primary sources before being stated as facts.
