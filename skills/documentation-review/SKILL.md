---
name: documentation-review
description: >-
  Review and improve Ostrya-admin Architecture Design Specification documents
  for logical reading order, canonical ownership, architectural consistency,
  evidence, terminology, and reference integrity. Use when writing, editing,
  reviewing, or reorganizing project documentation.
---
# Documentation Review

## Mission

Keep the Architecture Design Specification (ADS) coherent for human readers,
evidence-backed, internally consistent, and explicit about uncertainty. The
repository is documentation-first: described behavior is not proof of
implementation.

This Skill defines the focused review method. Shared project authority,
architecture context, writing rules, and change control are defined in
`AGENTS.md` and `skills/agents/SKILL.md`; do not duplicate those policies
here.

## Required context

Follow the relevant reading path in `AGENTS.md` and
`skills/agents/SKILL.md`. Then read:

- the applicable canonical ADS document and its parent or overview;
- preceding and following documents in the intended reader path;
- linked canonical sources and relevant inbound references;
- applicable accepted ADRs and owner-confirmed context;
- the relevant DocBake Skill and reference when using specialized syntax;
- primary external sources for claims that depend on standards or upstream
  behavior.

Read only the context needed for the review, but do not assess a changed page in
isolation when its neighbors or inbound links affect correctness.

## Review procedure

1. **Define scope.** Identify the requested outcome and the canonical document
   that owns each affected subject.
2. **Read in context.** Inspect the changed page with its parent, neighboring
   pages, canonical sources, and relevant inbound references.
3. **Check reader progression.** Follow the ADS sequence: Reader Guide, system
   architecture, component architecture, cross-component specifications,
   external references, decisions, and validation.
4. **Check conceptual order.** Ensure concepts are introduced before use and
   lifecycle stages appear in causal order.
5. **Check document integrity.** Review terminology, heading hierarchy, include
   placement, relative links, fragments, examples, diagrams, tables, and
   references.
6. **Verify external claims.** Use primary standards, exact upstream source, or
   official documentation. Record the version or commit examined when relevant.
7. **Check authority.** Distinguish owner decisions, project requirements,
   external requirements, version-specific upstream behavior, proposals, and
   open questions.
8. **Check architecture consistency.** Compare relevant claims with the
   authoritative project context, accepted ADRs, and canonical specifications.
   Treat the context file as orientation, not a substitute for detailed
   contracts.
9. **Remove duplication.** Keep one canonical explanation for each substantive
   topic; use concise summaries and links elsewhere.
10. **Report actionable findings.** Give severity, exact location, evidence,
    impact, and the smallest practical correction.

## Handling conflicts and uncertainty

Do not maintain a second checklist or copy of architectural decisions in this
Skill. For each relevant claim:

- trace it to confirmed context, an accepted ADR, a canonical specification,
  or a verified external requirement;
- compare the changed text with that source and inspect affected neighboring
  documents and cross-component contracts;
- classify conflicts as factual, terminological, scope-related, or unresolved;
- explain the impact and recommend the smallest safe correction.

Never silently change an owner decision, resolve a genuine open question by
guessing, or turn a proposal into a requirement. If project sources conflict
and their authority does not resolve the conflict, report it for the owner.

## Validation

Use existing documentation tooling, including DocBake, for supported parsing,
include, link, anchor, and formatting checks when relevant to the task. These
checks complement rather than replace semantic review.

Run appropriate non-destructive checks when documentation editing or
validation is part of the task, following the command and side-effect rules in
`AGENTS.md`. If a check is unavailable or not run, state that clearly. Never
report an unexecuted check as passed.

## Finding format

For each finding, include:

- **Severity:** blocking, high, medium, or low.
- **Location:** exact file and heading or stable anchor.
- **Evidence:** conflicting text, missing reference, or verified source.
- **Impact:** what a reader or implementation could misunderstand.
- **Recommendation:** the smallest correction that resolves the issue.

Separate confirmed defects from questions requiring an owner decision.
