# Contributing to Ostrya System Management Architecture

Thank you for your interest in improving Ostrya. Contributions are welcome:
architecture feedback, technical corrections, standards research,
documentation improvements, prototypes, and implementation work are all
valuable.

This repository currently serves as the project's architecture documentation
home. The architecture is being developed incrementally; it is not a claim
that the complete system has already been implemented.

## Ways to contribute

You can contribute by:

- Reviewing the architecture and identifying ambiguity or contradictions.
- Proposing improvements to component responsibilities or subsystem design.
- Finding missing lifecycle, recovery, security, or failure scenarios.
- Correcting or strengthening references to UAPI, Linux, Composefs, Ostrya,
  libostree, or other relevant projects.
- Improving the DocBake documentation structure and its clarity.
- Building prototypes or tests that validate architectural assumptions.
- Implementing components in accordance with the reviewed specifications.

You do not need to submit code to make a useful contribution. A well-supported
design review or a clearly explained issue can be equally valuable.

## Before opening an issue or pull request

For a substantial proposal, please include as much of the following as
applicable:

1. **Problem:** What is unclear, missing, unsafe, or unnecessarily complex?
2. **Proposal:** What change do you recommend?
3. **Rationale:** Why is the proposal better?
4. **Alternatives:** What other approaches were considered?
5. **Impact:** Which components, interfaces, storage formats, boot behavior,
   compatibility guarantees, or existing documents would be affected?
6. **Evidence:** Link to relevant specifications, source code, tests, or
   reproducible experiments.

Small corrections do not need this full structure.

## Architecture changes

Changes to architecture must not silently turn an unresolved proposal into a
confirmed requirement.

When changing a design decision:

- Identify the existing decision and the reason it is being reconsidered.
- Explain the consequences for Ostrya-admin, Ostrya-bootup, and their
  integration contract.
- Update affected specifications and cross-references.
- Update the decision record or add an Architecture Decision Record (ADR)
  when the change is significant.
- Identify migration or compatibility consequences where applicable.

Please avoid presenting assumptions about external projects as facts.
Claims about UAPI, Linux, Composefs, Ostrya, libostree, systemd, or another
bootloader should link to the relevant authoritative specification,
documentation, source, or reproducible test.

## Documentation conventions

The architecture documentation is written in English and built with DocBake.

- Follow the repository's `skills/docbake-docs/SKILL.md` instructions.
- Read the relevant files in `skills/docbake-docs/references/` before using
  specialized DocBake features.
- Keep documents focused on one subject and use stable explicit anchors for
  important cross-references.
- Use relative links for links within the documentation tree.
- Do not use raw HTML.
- Distinguish confirmed decisions, proposals, externally specified behavior,
  implementation status, and open questions.
- Do not invent API names, file formats, guarantees, or implementation
  details that have not been verified.
- Keep the assembled root document and its includes consistent.

Before submitting documentation changes, run the checks described in the
DocBake skill, including formatting and link/anchor validation, when the
required tooling is available. If validation could not be run, state that
clearly in the pull request.

## Review and acceptance

Contributions are subject to review. Opening a pull request does not imply
acceptance, and maintainers may request revisions, additional evidence, or
changes to scope.

For large architectural changes, begin with an issue or discussion so the
proposal can be considered before extensive implementation work.

Thank you for helping make the Ostrya architecture more accurate, explicit,
and useful.
