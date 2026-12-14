# Human-Readable Technical Writing Guidelines

These rules apply to every architecture, component, specification, reference,
decision, and validation document in this repository. Follow the DocBake skill
for Markdown syntax and formatting.

## 1. Write for a human reader

Write as if the reader is encountering the project for the first time. Do not
assume access to chat history, author intent, or the order in which files were
created.

- Introduce a concept before using it as a premise.
- Explain why a component or lifecycle step exists before listing its details.
- Keep cause, action, result, and failure behavior in a logical order.
- Use precise terms consistently; define shared terms in
  `architecture/terminology.md`.
- Expand an acronym on first use when it is not universally familiar to the
  intended technical audience.

## 2. Be concise without losing meaning

The target is the shortest text that communicates the complete and correct
meaning, not the shortest possible document.

- Remove repeated explanations, filler introductions, redundant conclusions, and
  statements that add no requirement, rationale, or useful context.
- Prefer one precise paragraph or a short list over several paragraphs repeating
  the same idea.
- Use a table only when it makes comparison, ownership, states, or traceability
  easier to scan.
- Do not split a coherent explanation into many tiny headings.
- Do not omit necessary assumptions, invariants, ordering constraints, failure
  cases, or unresolved questions merely to reduce length.

## 3. Give each topic one canonical home

Before writing a section, identify the document that owns the topic.

- Explain a rule fully in its canonical document.
- In other documents, state only the local consequence and link to the full
  rule.
- Do not copy the same workflow, definition, requirement list, or rationale into
  multiple files.
- When two documents have genuinely different scopes, state the distinction
  explicitly and cross-reference each other.
- When consolidating documents, preserve unique information and update inbound
  links before removing the old source.

A cross-reference must tell the reader why the linked document matters, not
merely say "see here".

## 4. Organize explanations in a natural sequence

Choose only the sections the subject needs. A useful order, when applicable, is:

1. Purpose and scope.
2. Context and relevant concepts.
3. Ownership and inputs.
4. Main model or ordered workflow.
5. Invariants and safety constraints.
6. Failure, interruption, recovery, and cleanup.
7. Related contracts, decisions, and references.
8. Open questions.

Do not force this template onto a short reference or glossary entry. Do not put
failure handling before explaining the normal operation unless the subject
requires it.

For a workflow, make the order explicit. Distinguish preparation, publication,
activation, execution, success, and cleanup where those are separate stages. Use
numbered steps only when order is meaningful.

## 5. Make authority and uncertainty visible

Distinguish these kinds of statements:

- **Confirmed decision** — explicitly approved by the owner.
- **Normative project requirement** — an approved rule implementations must
  obey.
- **Upstream requirement/behavior** — established by a cited standard or
  upstream implementation.
- **Proposed design** — a recommendation awaiting owner approval.
- **Open question** — unresolved, with impact and evidence needed.
- **TBD** — a detail not yet established.

Use normative terms such as MUST, MUST NOT, SHOULD, and MAY only when their
meaning is clear and justified. Do not use "should" ambiguously. A
recommendation is not a requirement, and a standard's requirement is not
automatically an Ostrya project decision.

## 6. Keep references useful and local

Place a reference near the claim it supports. Prefer primary sources and exact
links to the relevant standard section, API, source file, test, or pinned
commit. Explain the relevance of the source when it is not self-evident.

Do not use a general project homepage to support a detailed API or behavioral
claim when a primary source is available. Do not invent URLs, symbols, version
numbers, section numbers, or line numbers.

## 7. Use DocBake deliberately

- Follow `skills/docbake-docs/SKILL.md` for includes, anchors, links, captions,
  tables, diagrams, and formatting.
- Use stable explicit anchors for sections referenced from other files.
- Keep links relative and verify their target and fragment.
- Use diagrams only when they clarify structure, sequence, or ownership.
- Avoid raw HTML and GitHub-only Markdown extensions unsupported by DocBake.
- Keep headings descriptive and hierarchical; do not use heading levels for
  visual styling.

## 8. Review the complete reading path

Before presenting a change, read the changed document together with its parent,
previous section, next section, and all documents it links to.

Check that:

- the reader has enough context at each point;
- the order of ideas and lifecycle steps is correct;
- terms and status labels are consistent;
- the same information is not explained twice;
- cross-references are specific and valid;
- no accepted decision is contradicted;
- the document remains understandable when read independently;
- the change improves the ADS without adding unnecessary volume.
