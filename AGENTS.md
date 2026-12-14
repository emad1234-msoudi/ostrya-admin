# Repository Instructions for AI Agents

This repository maintains the Architecture Design Specification (ADS) for
Ostrya-admin, Ostrya-bootup, and their shared contracts. Human engineers are the
primary audience; AI-assisted work must follow the same architecture, evidence,
and change-control standards.

## Start here

Read these instructions first. Then read:

1. `skills/agents/SKILL.md` — repository-wide project context and working rules.
2. `skills/agents/architecture-context.md` — owner-confirmed architecture context.
3. `skills/agents/documentation-structure.md` — ADS hierarchy and canonical ownership.
4. `skills/agents/evidence-and-decisions.md` — evidence, uncertainty, and decision status.
5. `skills/agents/writing-guidelines.md` — documentation style.
6. `skills/docbake-docs/SKILL.md` — DocBake authoring rules, when working on documentation.
7. The relevant canonical documents, source code, tests, and primary external references for the task.

Load a specialized Skill only when its trigger applies:

- `skills/repository-quality/SKILL.md` — repository changes, implementation,
  builds, tests, and change verification.
- `skills/documentation-review/SKILL.md` — substantive documentation review,
  editing, or reorganization.

Do not load every Skill for every task. Follow the smallest relevant reading
path.

## Working rules

- Understand the existing project, branch, working tree, architecture, and local
  instructions before changing anything.
- Establish the requested outcome and its boundaries. Make the smallest coherent
  change that achieves it.
- Preserve owner-confirmed decisions and established component boundaries. Never
  invent APIs, behavior, requirements, or implementation evidence.
- Prefer existing project conventions, dependencies, tools, and workflows. Do
  not add scripts, frameworks, dependencies, CI jobs, or infrastructure without
  a concrete need.
- Do not perform unrelated cleanup, broad refactoring, speculative improvements,
  or duplicate work.
- Ask the owner only when a missing decision or ambiguity blocks safe progress.
  Do not ask for information already present in the repository.
- Keep explanations and progress reports concise. Report material findings and
  decisions, not routine internal steps.

## Build, test, and command execution

When implementation, build, test, or validation is part of the task, identify
and use the project's existing documented commands and relevant checks. Run
non-destructive local commands when they provide meaningful evidence for the
requested change; do not require a separate request for every ordinary build or
test.

Before running commands, understand their scope and side effects. Do not run
destructive, privileged, deployment, publishing, remote mutation,
credential-sensitive, or externally consequential commands without explicit
authorization. Do not install dependencies or change the environment unless
needed and authorized.

For documentation-only tasks, use the documentation workflow and relevant
DocBake checks when appropriate. Do not run unrelated builds or checks.

Never claim a command, build, test, review, or source inspection succeeded
unless it was actually performed and its result observed. Distinguish passed,
failed, not run, and not applicable. Diagnose failures from evidence; do not
hide them, blindly retry, or change unrelated files to silence them.

## Change control

An explicit request authorizes work only within its stated scope. Inspection or
planning alone does not authorize modifications.

- Keep changes focused and reviewable.
- Do not commit unless the owner explicitly authorizes a commit.
- Do not push, publish, deploy, or open a pull request unless explicitly
  authorized.
- Never rewrite shared history or force-update a branch unless explicitly
  authorized.
- Before finishing, summarize changed paths, important decisions, checks
  actually run and their results, and any remaining limitations.

## Authority and maturity

The owner's explicit decisions, preserved in
`skills/agents/architecture-context.md` and accepted ADRs, take precedence over
assumptions in drafts. Verify external standards and upstream behavior against
primary sources when making claims about them.

The ADS is a developing architecture specification. The presence of a document
does not make the architecture final, implemented, or runtime-validated. Keep
project decisions, normative requirements, upstream facts, proposals, and
unresolved matters distinct.
