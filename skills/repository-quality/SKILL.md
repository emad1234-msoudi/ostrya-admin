---
name: repository-quality
description: >-
  Guide focused AI-assisted development and verification in the Ostrya-admin
  repository. Use when changing repository files or implementation, inspecting
  project structure, building, testing, diagnosing failures, or reviewing the
  quality of a change.
---
# Repository Quality

## Mission

Make repository changes that are correct, focused, understandable, and
verifiable. Help the agent understand the project before acting, use its
existing development workflow, and provide honest evidence about the result.

This Skill is guidance for an AI agent. It is not an autonomous agent, build
system, test framework, CI engine, or request to add automation.

## Required context

1. Read the root `AGENTS.md`.
2. Read `skills/agents/SKILL.md` and the relevant architecture context.
3. Inspect the current branch, working-tree state, repository structure, and
   applicable local instructions.
4. Read the relevant source files, tests, configuration, and canonical
   documentation before changing them.
5. Read `skills/documentation-review/SKILL.md` as well when the task includes
   substantive documentation review or editing.

Do not inspect unrelated areas merely to complete a checklist. Expand the scope
only when dependencies or evidence require it.

## Development workflow

### 1. Understand before changing

- Restate the requested outcome internally as a concrete, bounded task.
- Identify the component and its responsibilities.
- Trace relevant code paths, public interfaces, data flow, and existing tests.
- Check the repository's current conventions and existing solutions before
  introducing a new one.
- Distinguish confirmed behavior from assumptions and missing information.

Do not start editing based only on a filename, an error excerpt, or an assumed
architecture when the surrounding implementation can be inspected.

### 2. Plan the smallest coherent change

- Identify the files that genuinely need to change and why.
- Preserve public interfaces and compatibility unless the task requires changing
  them.
- Prefer existing dependencies and abstractions.
- Avoid duplicate helpers, parallel implementations, unnecessary wrappers,
  speculative generalization, and unrelated refactoring.
- Do not add scripts, dependencies, frameworks, services, workflows, or
  infrastructure unless a concrete requirement justifies them.
- If a safer or simpler existing mechanism already solves the problem, use it.

For a small, clear task, keep planning proportionate; do not produce ceremonial
plans or ask for approval at every intermediate step.

### 3. Implement deliberately

- Make changes that directly serve the requested outcome.
- Follow the language, formatting, error-handling, and testing conventions
  already used in the repository.
- Keep responsibilities and module boundaries clear.
- Update tests and documentation when the behavior or public contract changes.
- Do not change unrelated files merely to make the diff look more comprehensive.
- Do not suppress, weaken, or delete a failing test just to obtain a green
  result. Fix the underlying issue or explain why it cannot be fixed within
  scope.

### 4. Build and test

When implementation or validation is part of the task:

1. Identify the project's documented build and test commands.
2. Select checks relevant to the changed code and its dependencies.
3. Run appropriate non-destructive local checks; a normal build or test does not
   require separate authorization for each command.
4. Inspect the complete relevant output and exit status.
5. If a check fails, diagnose the cause before deciding whether another run or a
   code change is appropriate.
6. Re-run affected checks after fixes.
7. Report checks that were not run and why.

Do not invent commands or assume a tool exists. Do not install packages, modify
system configuration, use elevated privileges, access credentials, contact
external services, or run commands with destructive or remote side effects
without the authorization required by `AGENTS.md`.

A successful build proves only that the relevant build completed. It does not by
itself prove correctness, security, architectural compliance, or runtime
behavior.

### 5. Review the resulting change

Before finishing, inspect the complete diff and check for:

- accidental or unrelated edits;
- duplicated logic or documentation;
- stale names, paths, links, or references;
- broken interfaces or missed call sites;
- missing or misleading tests;
- generated files, temporary files, secrets, or environment-specific data;
- claims that exceed the evidence collected.

Keep the final diff as small as practical without omitting necessary fixes.

## Failure diagnosis

When a build, test, or command fails:

- preserve the original error and relevant context;
- identify the failing layer (environment, dependency, configuration, source,
  test, or external service) using evidence;
- trace the failure to its cause instead of guessing from the final error line;
- make only fixes that belong to the authorized task;
- do not repeatedly retry unchanged commands without a reason;
- do not hide failures or describe an incomplete check as successful.

If the failure is outside the task or cannot be diagnosed with available
evidence, state the limitation and the next useful diagnostic step.

## Repository structure and automation

- Respect existing directory ownership and naming conventions.
- Place reusable agent guidance in the appropriate Skill rather than scattering
  repeated rules across files.
- Prefer existing project tooling and CI workflows.
- Do not create a custom checker when an existing tool already covers the need.
- Do not add automation simply because a task could theoretically be automated.
- Keep scripts and workflows out of scope unless the owner requests them or a
  demonstrated project requirement makes them necessary and the owner approves.

## Reporting

Keep the report concise and factual. Include:

- the outcome and the important paths changed;
- the reason for any non-obvious design choice;
- build, test, and validation commands actually run, with their observed
  results;
- relevant checks not run and why;
- unresolved issues or limitations.

Never claim that a build, test, or check passed unless it was executed and its
result observed.
