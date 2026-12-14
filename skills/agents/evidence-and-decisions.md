# Evidence, References, and Architecture Decision Rules

## 1. Evidence hierarchy

Use the strongest available evidence for each technical claim:

1. Published standards and specifications for normative requirements.
2. Exact upstream source code and tests at the relevant version or commit.
3. Official upstream API documentation and manuals.
4. Maintainer-authored design documents and release notes.
5. Secondary technical material as supporting context only.

Do not use a project homepage as proof of detailed implementation behavior when
a primary source is available.

## 2. External behavior and project policy

Keep these distinct:

- **External requirement** — required by an applicable standard.
- **Upstream behavior** — implemented or documented by a named upstream version.
- **Project requirement** — an owner-approved Ostrya rule.
- **Boot Manager behavior** — behavior of a specific implementation and version.
- **Proposal** — a possible design not yet approved.

In particular, do not treat systemd-boot behavior as a universal BLS
requirement. Do not claim Visor compatibility without examining its actual
specification and implementation. Verify the current UAPI BLS, UKI, and Linux
filesystem hierarchy text directly. The BLS `extra` key is part of the UAPI
specification; cite the exact current wording when describing its permitted use
and behavior.

## 3. libostree research

libostree is a behavioral reference for immutable-OS administration, not a
requirement to reproduce its internals.

For each relevant feature, record:

- the actual concept, API, or behavior;
- the exact version, source file, API item, or manual section examined;
- the problem it solves;
- whether Ostrya inherits, adapts, replaces, or excludes it;
- why that mapping is appropriate;
- differences caused by Composefs, Ostrya's repository model, separate Bootup,
  and the project's boot-artifact architecture;
- relevant compatibility or migration implications.

Do not assume OSTree checkout, hardlink, mutable-root, or path semantics map to
Composefs. A feature name shared with libostree does not prove equivalent
behavior.

## 4. Citation quality

Every non-trivial external technical claim needs a nearby reference. Prefer
exact links to normative sections, API items, source files, tests, and
commit-pinned code. Record version context.

A useful reference entry states:

- source and version/commit;
- exact URL and relevant section, API, file, or symbol;
- what the source establishes;
- what it does not establish;
- how the project uses the information.

Never fabricate line numbers, symbols, section numbers, or source URLs. If a
claim has not been checked, label it as unverified or leave it open.

## 5. Decision, evidence, and implementation status

These are separate dimensions. Do not combine them into one status field or use
one as evidence for another.

### Decision lifecycle

Use these statuses for project decisions and ADRs:

- **Proposed** — awaiting owner approval.
- **Accepted** — explicitly approved by the owner.
- **Superseded** — replaced by a later accepted decision; retain its history.
- **Deprecated** — no longer recommended or supported, with the reason recorded.

Only the owner may accept a project decision unless authority has been
explicitly delegated. A commit, implementation, or repeated statement does not
itself accept a decision.

### Evidence status

Use these labels when evidence maturity needs to be stated:

- **Unverified** — not checked against the required source or test.
- **Source-verified** — checked against the cited primary source at the stated
  version.
- **Test-verified** — demonstrated by an identified test with recorded scope and
  result.

### Implementation status

Use **Not implemented** or **Implemented** only when useful. An Implemented
claim must identify the relevant implementation revision or other concrete
evidence. Implementation alone does not mean the behavior is test-verified.

### Content authority labels

Where a reader could otherwise confuse different kinds of statements, use:

- **Confirmed decision**
- **Normative project requirement**
- **Upstream requirement/behavior**
- **Proposed design**
- **Open question**
- **TBD**

These labels describe the authority or maturity of content, not the ADR
lifecycle or implementation state.

## 6. Architecture Decision Records

Use an ADR when a decision materially constrains multiple components or future
implementation. Each ADR should include:

- stable identifier and title;
- decision status and date, where known;
- context and problem;
- decision;
- alternatives considered;
- consequences and trade-offs;
- related canonical documents and references.

Only the owner can move a project decision to Accepted. Keep superseded
decisions for history and link them to their replacements. The ADR records why a
decision was made; the canonical architecture or specification document
describes its current consequences and requirements.

## 7. Handling uncertainty

For every material unresolved matter, record:

- the question;
- why it matters;
- affected components and documents;
- evidence needed to resolve it;
- whether it blocks implementation or only refinement;
- any current owner decision that constrains the answer.

Do not resolve ambiguity by guessing. Use TBD for a missing detail, not as a
substitute for explaining a known open question. Avoid ambiguous "should": say
whether a statement is a requirement, recommendation, or proposal.

## 8. Consistency review

Before presenting a package, check that:

- terminology matches the canonical glossary;
- component ownership is unambiguous;
- no statement contradicts an Accepted ADR or confirmed owner decision;
- upstream behavior is separated from project policy;
- claims have adequate, nearby evidence;
- links and anchors resolve;
- lifecycle descriptions cover normal operation and relevant failure, recovery,
  and cleanup paths;
- GC and locking account for concurrent and in-progress operations;
- online and offline behavior are addressed where relevant;
- evidence and implementation status are not overstated.
