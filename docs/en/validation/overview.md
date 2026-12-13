# Validation and ADS Finalization {#validation-overview}

## Purpose and limits

This section tracks whether the architecture is complete enough to review,
implement, and test. It connects requirements to their owning documents,
maps selected upstream capabilities, describes expected scenarios, and records
acceptance criteria and unresolved questions.

Validation material is a plan and traceability record unless it includes
identified test evidence and results. A requirement marked covered means that
the documentation addresses it; it does not mean that implementation or runtime
behavior has passed a test.

## Document map

- [Requirements Matrix](requirements-matrix.md) traces architectural
  requirements to their owners and current documentation coverage.
- [libostree Feature Parity](feature-parity-matrix.md) tracks researched
  similarities and deliberate differences; it is not a requirement to copy
  libostree.
- [Boot and Lifecycle Scenarios](boot-scenarios.md) describes normal and
  boundary-case flows that implementations must exercise.
- [Failure Injection and Recovery Scenarios](failure-scenarios.md) describes
  interruption, corruption, contention, and recovery cases.
- [Acceptance Criteria](acceptance-criteria.md) defines observable criteria
  for future implementation and conformance testing.
- [Open Questions and Decision Register](open-questions.md) records unresolved
  details, their impact, and the evidence or decision needed to close them.

## Reading validation status

Use the status and evidence definitions in
[Architecture Terminology](../architecture/terminology.md). Documentation
coverage, decision acceptance, source verification, implementation, and
test verification are separate dimensions. Do not infer one from another.

The owning architecture, component, or specification document remains the
canonical source for a requirement. This section links requirements to those
sources and identifies gaps; it does not restate their full technical content.
