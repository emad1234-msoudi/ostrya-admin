# Contributing to the Architecture {#documentation-contributing}

## Welcome

Ostrya is an open project, and contributions are welcome from people with
different backgrounds and levels of experience. You do not need to be an
experienced Rust developer to make a useful contribution. At this stage, the
repository is primarily an architecture and specification project, so careful
research, review, documentation, and design feedback are especially valuable.

This page explains how to contribute to the ADS itself. The repository-level
[CONTRIBUTING.md](https://github.com/emad1234-msoudi/ostrya-admin/blob/main/CONTRIBUTING.md)
describes the practical GitHub contribution process and applies to code,
documentation, research, and other changes.

## Current development stage

The repository currently contains architecture documentation and supporting
project material. Ostrya-admin and Ostrya-bootup do not yet have an
implementation here. This is intentional: the architecture and shared contracts
are being specified before implementation work begins.

Do not assume that a documented module, API, workflow, or feature already exists
in code. If you want to contribute implementation work, first identify the
relevant accepted design and open questions. If an implementation detail is not
specified, propose and review it rather than silently inventing a contract.

## Ways to contribute

Contributions are welcome in all of the following areas:

- **Architecture review:** identify missing responsibilities, unclear
  boundaries, inconsistent lifecycle behavior, or unhandled scenarios.
- **Technical research:** investigate Rust APIs, Ostrya, Composefs, Linux
  facilities, UAPI specifications, libostree, or Boot Manager interoperability.
- **Design proposals:** improve data models, public API boundaries, transaction
  behavior, recovery, security, or operational workflows.
- **Documentation:** correct explanations, improve reading order, add
  evidence-backed material, improve links, or help with future translations.
- **Validation design:** add requirements, test scenarios, failure cases,
  acceptance criteria, or reproducible experiments.
- **Prototypes and tests:** explore a design assumption and report what the
  experiment establishes and what it does not.
- **Implementation:** contribute Rust code or other implementation material when
  the relevant architecture and interfaces are sufficiently defined.
- **Project support:** improve issue reports, review pull requests, help users
  understand the design, or improve project organization.

A contribution does not need to include code. A precise issue describing a
reproducible inconsistency can be as valuable as a code change.

## Before changing the architecture

For a substantial proposal, explain:

1. **Problem:** what is unclear, missing, incorrect, or unnecessarily complex?
2. **Proposal:** what change do you recommend?
3. **Rationale:** why is it better, and what constraints does it satisfy?
4. **Alternatives:** which other approaches were considered?
5. **Impact:** which components, contracts, documents, storage areas, or
   lifecycle operations are affected?
6. **Evidence:** which standards, upstream source, tests, or experiments support
   the proposal?

Keep accepted decisions distinct from proposals and unresolved questions. Only
the project owner may accept a project-specific architectural decision unless
that authority has been explicitly delegated. A merged wording change must not
silently change the system's architecture.

## Working on documentation

The ADS is written in English and built with DocBake. Before editing:

- Read the [Reader Guide](reader-guide.md) to understand the document set.
- Read the relevant component or specification overview before changing a
  detailed document.
- Follow the repository's `AGENTS.md`, the skills in `skills/agents/`, and
  `skills/docbake-docs/SKILL.md`.
- Update the canonical document for a topic instead of creating a parallel
  explanation.
- Use relative links within `docs/en/` and stable explicit anchors for important
  references.
- Cite primary sources for external technical claims.
- Mark proposals, TBDs, and open questions explicitly.
- Review the parent page, neighboring documents, and inbound links when changing
  structure.

Do not use documentation edits to imply that an implementation or test exists.

## Working with AI coding agents

AI-assisted contributions are welcome. Contributors may use AI tools to
understand the repository, research technical questions, draft documentation,
review changes, write tests, prototype ideas, or help implement accepted
architecture.

AI assistance does not replace contributor responsibility. A human contributor
must review the proposed changes, verify important technical claims, understand
the resulting diff, and remain responsible for the contribution.

Before an AI agent makes a substantive change, provide it with the repository
and ask it to read the project guidance in this order:

1. `AGENTS.md` — repository-wide instructions and change-control rules.
2. `skills/agents/SKILL.md` — mandatory project workflow for agents.
3. `skills/agents/architecture-context.md` — owner-confirmed architecture
   context and constraints.
4. `skills/agents/documentation-structure.md` — canonical document ownership and
   hierarchy.
5. `skills/agents/writing-guidelines.md` — writing and consistency rules.
6. `skills/agents/evidence-and-decisions.md` — evidence, uncertainty, and
   decision authority.
7. `skills/docbake-docs/SKILL.md` — DocBake authoring and validation rules.
8. The relevant ADS documents and primary upstream sources for the task.

An AI agent must not rely only on a short prompt, the README, or a previous
conversation. It must inspect the current repository state and the relevant
documents. It must not invent project decisions, APIs, paths, metadata fields,
or upstream behavior. It must preserve the component boundaries and distinguish
Ostrya repository responsibilities, Ostrya-admin responsibilities, Ostrya-bootup
responsibilities, and the external Boot Manager.

For implementation work, the agent must first establish what is already
implemented, what is specified, and what remains unresolved. It must not
silently fill architectural gaps with guessed behavior. Where a design decision
is missing, it should explain the gap and propose options for review.

AI agents must follow the same contribution and review process as human
contributors. They may prepare changes, but must not bypass project change
control or claim that code, builds, tests, or deployments succeeded without
actually running and observing them.

## Technical evidence and research

Prefer primary sources: published standards, official documentation, exact
upstream source revisions, and tests. When researching a behavior, record the
version or commit examined. Explain what the evidence establishes and what it
does not establish.

In particular:

- libostree is a behavioral reference, not a template whose paths and storage
  semantics should be copied.
- Composefs behavior must be checked against its own documentation and source.
- UAPI requirements must not be confused with stricter Ostrya project policy.
- A Boot Manager's implementation behavior must not be described as a universal
  BLS guarantee.
- Ostrya repository operations belong to the Ostrya library, not to Ostrya-admin
  reimplemented internals.

## Review checklist

Before submitting a contribution, check that:

- the change solves a clearly stated problem;
- the correct canonical document or component owns the content;
- relevant accepted decisions and architectural boundaries are preserved;
- external claims have adequate evidence;
- links, anchors, and DocBake structure are valid;
- no proposal is presented as an accepted requirement;
- no design is presented as implemented without evidence;
- the complete diff is understandable and focused.

For the GitHub workflow, branch and pull-request expectations, commit guidance,
and checks, follow the repository-level
[CONTRIBUTING.md](https://github.com/emad1234-msoudi/ostrya-admin/blob/main/CONTRIBUTING.md).
