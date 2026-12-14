# Contributing to Ostrya System Management Architecture

Thank you for your interest in Ostrya. Contributions are welcome across the full
project lifecycle: architecture design, technical research, documentation,
prototypes, tests, and implementation.

This repository is currently the public architecture-documentation home for
Ostrya-admin and Ostrya-bootup. The architecture is being specified
incrementally; the presence of a design document does not imply that the
corresponding feature has been implemented.

For the architecture-specific contribution guide, including the current
documentation-first stage and AI-assisted work, see
[docs/en/contributing.md](docs/en/contributing.md).

## Ways to contribute

You are welcome to contribute:

- Architecture reviews and proposals for improving the design.
- Corrections to technical statements, standards references, and upstream
  behavior descriptions.
- Missing requirements, edge cases, security considerations, and failure
  scenarios.
- Improvements to component boundaries, APIs, storage models, and lifecycle
  workflows.
- DocBake documentation and translation improvements.
- Prototypes, experiments, and tests that provide evidence for or against
  architectural choices.
- Implementation work that follows the reviewed architecture.
- Issue triage, pull-request review, examples, and other project support.

A contribution does not need to contain code. Design feedback and research that
improve correctness, clarity, safety, or maintainability are valuable.

## Before proposing a substantial change

Please include the following where applicable:

1. **Problem** — identify the ambiguity, omission, defect, or limitation.
2. **Proposal** — describe the change you recommend.
3. **Rationale** — explain why it improves the architecture.
4. **Alternatives** — summarize other viable approaches and their trade-offs.
5. **Impact** — identify affected components, interfaces, metadata, storage,
   boot behavior, compatibility, and documents.
6. **Evidence** — provide authoritative specifications, upstream source, tests,
   or reproducible experiments.

Small editorial corrections do not require this full structure.

## Architecture and decision changes

Do not silently convert an unresolved proposal into an accepted project
requirement.

For a material design change:

- Identify the existing decision and explain why it should be reconsidered.
- Describe consequences for Ostrya-admin, Ostrya-bootup, Ostrya, and their
  interfaces.
- Identify affected specifications, references, and validation material.
- Update or add an Architecture Decision Record (ADR) when appropriate.
- Explain migration, compatibility, and recovery implications.

Project-specific decisions require maintainer review. A discussion, issue, or
pull request is not automatically an accepted architectural decision.

## Technical evidence

Claims about UAPI, Linux, Composefs, Ostrya, libostree, systemd, or another Boot
Manager must be supported by the relevant authoritative specification, official
documentation, source code, tests, or reproducible experiments.

Clearly distinguish normative requirements in a published standard, behavior
implemented by a particular project or version, stricter policy chosen by
Ostrya, and recommendations that have not been accepted.

Do not assume that behavior of one Boot Manager applies to all BLS consumers. Do
not assume that libostree paths, APIs, checkout mechanics, or storage semantics
map directly to Ostrya's Composefs model.

## Documentation conventions

The architecture documentation is written in English and assembled with DocBake.

- Follow [AGENTS.md](AGENTS.md) and the relevant Agent skill under
  [skills/agents/](skills/agents/).
- Follow [skills/docbake-docs/SKILL.md](skills/docbake-docs/SKILL.md).
- Read relevant DocBake reference files before using specialized syntax.
- Keep each document focused on its assigned subject.
- Use stable explicit anchors for important cross-references.
- Use relative links for links within the documentation tree.
- Do not use raw HTML.
- Keep the root include tree synchronized with the approved document hierarchy.
- Mark proposals, open questions, and unverified claims explicitly.

Run DocBake validation when the repository owner authorizes tool execution and
the required tooling is available. If validation is not run, state that clearly;
never claim a build or link check passed without running it.

## Working with AI agents

AI-assisted contributions are welcome, including research, architecture review,
documentation, prototyping, tests, and implementation. An AI agent is a tool for
the contributor, not an authority on project decisions. The human contributor
remains responsible for the submitted change.

Before substantive work, give the agent access to the current repository and
require it to read, in order:

1. [AGENTS.md](AGENTS.md) — repository instructions and change control.
2. [Agent skill](skills/agents/SKILL.md) — mandatory project workflow.
3. [Architecture context](skills/agents/architecture-context.md) —
   owner-confirmed decisions, component boundaries, and constraints.
4. [Documentation structure](skills/agents/documentation-structure.md) —
   canonical document ownership and reading order.
5. [Writing guidelines](skills/agents/writing-guidelines.md) — human-readable
   technical writing rules.
6. [Evidence and decisions](skills/agents/evidence-and-decisions.md) — evidence
   hierarchy, uncertainty, and decision authority.
7. [DocBake skill](skills/docbake-docs/SKILL.md) — documentation authoring and
   validation rules.
8. The relevant architecture documents and primary external sources.

Do not ask an agent to work from a short project summary or chat history alone.
It must inspect the current files and verify the details relevant to its task.
It must not invent APIs, paths, metadata fields, decisions, or upstream
behavior, and it must not treat a proposal as an accepted requirement.

For implementation work, the agent must first identify what is already
implemented, what is specified, and what remains unresolved. If an interface or
behavior is not defined, it must report the gap and propose options for review
instead of silently choosing one. Agents must preserve the boundaries between
the Ostrya repository library, Ostrya-admin, Ostrya-bootup, and the external
Boot Manager.

AI-generated changes follow the same review, evidence, and change-control
requirements as human-written changes. Review the complete diff, understand the
result, and verify technical claims before submission. Never claim a build,
test, or deployment passed unless it actually ran and succeeded.

## Pull-request workflow

1. Check the existing issues and discussions before starting substantial work.
2. Fork the repository or create a feature branch from the current `main`
   branch.
3. Keep each pull request focused on one coherent change.
4. Include the problem, proposed change, rationale, affected areas, and
   verification performed in the pull-request description.
5. Link related issues, decisions, and source references.
6. Respond to review feedback and update the branch as needed.

Do not include unrelated formatting or generated output in a focused change.

## Commit guidance

Use clear, scoped commit messages. Examples:

- `docs: clarify deployment identity`
- `docs: add Composefs recovery scenarios`
- `arch: propose transaction boundary`
- `research: verify UAPI boot entry behavior`
- `feat: implement reviewed sysroot API`
- `test: cover deployment publication failure`

A commit message should describe the change, not claim that an unimplemented
feature is complete.

## Review and acceptance

Substantial changes are subject to review. Maintainers may request revisions,
additional evidence, narrower scope, or a decision record before accepting a
change.

For large architectural changes, start with an issue or discussion when possible
so the proposal can be reviewed before extensive work begins.

Thank you for helping make Ostrya's architecture accurate, explicit, and
implementable.
