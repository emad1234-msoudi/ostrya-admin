# Evidence, References, and Architecture Decision Rules

## 1. Evidence hierarchy

Use the strongest available evidence for each technical statement:

1. The applicable published standard or specification, for normative requirements.
2. The exact upstream source code and tests at the relevant version or commit,
   for implementation behavior.
3. Official upstream API documentation and manuals, for documented API contracts.
4. Maintainer-authored design documents and release notes.
5. Secondary technical material, only as supporting context.

Do not cite a project's home page as proof of a detailed implementation behavior
when source code, API docs, or a standard is available.

## 2. Required treatment of libostree

libostree is the principal behavioral reference for general immutable-OS
administration concepts. It is not a requirement to reproduce libostree internals.

For each relevant feature, document:

- the actual libostree concept/API/behavior;
- the exact version, source file, API reference, or manual section examined;
- the problem the feature solves;
- whether Ostrya-admin inherits, adapts, replaces, or excludes it;
- the reason for that mapping;
- differences caused by Composefs, the Ostrya repository model, the separate
  Ostrya-bootup component, and the project's boot-artifact architecture;
- any compatibility or migration implications, if relevant.

Do not assume that an OSTree checkout, hardlink deployment tree, mutable root,
or OSTree-specific path maps directly to the Composefs model.

Important feature areas to investigate include Sysroot lifecycle, online/offline
management, locking, Deployment creation/finalization, staged deployments,
upgrade/origin handling, booted Deployment detection, rollback, pinning,
deployment ordering, bootloader entry management, cleanup, and recovery. This is
a research checklist, not a declaration that every feature must be copied.

## 3. Standards versus implementation profiles

Clearly distinguish:

- what UAPI or another standard requires;
- what a specific bootloader or stub implements;
- what the Ostrya project chooses as a stricter profile;
- what is merely a proposal.

In particular, do not treat systemd-boot behavior as a universal BLS requirement.
Do not treat Visor capabilities as established without examining its actual
specification and implementation.

The UAPI BLS, UKI, and Linux filesystem hierarchy documents must be read directly
for relevant claims. The owner's explicit correction is that BLS includes the
`extra` key for additional EFI executable material such as PE Addons; verify and
quote the current normative text accurately rather than repeating an earlier
unsupported objection.

## 4. Citations and reference quality

Every non-trivial external technical claim should have a nearby reference. Prefer
deep links to exact specification sections, source files, API items, or commits.
Record version context. If a source changes over time, pin the reference to a
release or commit where possible.

A reference document should include:

- source/project name;
- version or commit examined;
- source URL;
- exact relevant section, API, file, or symbol;
- what the source establishes;
- what it does not establish;
- how the project uses the information.

Never fabricate line numbers, section numbers, API names, or source URLs.

## 5. Architecture Decision Records

Use an ADR when a decision materially constrains multiple components or future
implementation. Each ADR should include:

- Title and stable identifier.
- Status (proposed, accepted, superseded, or deprecated).
- Date, where known.
- Context and problem.
- Decision.
- Alternatives considered.
- Consequences and trade-offs.
- Related documents and references.

Only the owner can move a project-specific decision to accepted unless the owner
has explicitly delegated that authority. Keep superseded decisions in history and
link to their replacements; do not silently erase decision history.

## 6. Handling uncertainty

For each unresolved matter, record:

- the question;
- why it matters;
- affected components and documents;
- evidence needed to resolve it;
- whether it blocks implementation or only refinement;
- current owner decision, if any.

Do not resolve ambiguity by guessing. Do not use "should" ambiguously: identify
whether it expresses a normative requirement, a recommendation, or a proposal.

## 7. Consistency checks

Before presenting a package, check at least:

- terms match the shared glossary;
- ownership boundaries do not overlap;
- no statement contradicts an accepted ADR;
- upstream behavior is accurately distinguished from project policy;
- every cross-reference resolves conceptually and uses stable anchors;
- every important lifecycle has creation, success, failure, interruption, and
  cleanup considerations;
- GC and locking claims account for concurrent and in-progress operations;
- online and offline behavior are both addressed where relevant.
