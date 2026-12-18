# Reader Guide {#reader-guide}

## Purpose

This guide explains how to read the Ostrya System Management Architecture Design
Specification (ADS), where its authority comes from, and how mature its contents
are. The ADS describes the intended architecture of Ostrya-admin, Ostrya-bootup,
and their shared contracts around the Ostrya repository library and
Composefs-based operating-system images.

For the project purpose and high-level component overview, start with the
[Introduction](introduction.md). For contribution expectations, see
[Contributing](contributing.md). The repository-level
[README](https://github.com/emad1234-msoudi/ostrya-admin/blob/main/README.md)
and [Contributing
Guide](https://github.com/emad1234-msoudi/ostrya-admin/blob/main/CONTRIBUTING.md)
describe the repository and practical GitHub workflow.

## Audience

The ADS is intended for engineers reviewing, designing, implementing, or
validating the system. It assumes familiarity with Linux, filesystems,
initramfs, and operating-system administration, but introduces project-specific
concepts before relying on them.

## Maturity

The ADS is a developing architecture specification. Its document packages are
organized and reviewed incrementally; their presence does not mean that every
design question is resolved or that the system has been implemented.

Read each statement according to its stated authority and evidence. A described
workflow is not implementation evidence, a proposed mechanism is not an accepted
decision, and a validation scenario is not proof that a test passed. Unresolved
matters remain explicit in the relevant document and in the [Open Questions
Register](validation/open-questions.md).

## Authority and evidence

The ADS distinguishes the following sources:

- **Confirmed project decisions** record choices explicitly approved by the
  project owner. Their rationale may be recorded in an ADR.
- **Normative project requirements** define behavior required by this
  architecture. They must be traceable to an approved decision or specification.
- **External requirements** come from applicable standards such as UAPI.
- **Upstream behavior** describes a named version or revision of an external
  project, such as Ostrya or libostree.
- **Proposals** describe designs that have not been approved.
- **Open questions and TBDs** identify unresolved decisions or details.

Evidence status and implementation status are separate from decision status.
Consult the relevant references and validation documents before treating a
technical claim as verified. Deferred proposals are explanatory history, not
current requirements or a roadmap.

## Reading paths

The compiled ADS follows the system's conceptual structure:

1. **Introduction and reader orientation** explain the project, its purpose,
   component roles, current maturity, and how to navigate the documentation.
2. **System architecture** introduces scope, component boundaries, principles,
   storage, State and Deployment concepts, boot, security, and reliability.
3. **Ostrya-admin** explains the management library and its Sysroot, State,
   Deployment, upgrade, activation, runtime, transaction, boot-resource,
   garbage-collection, recovery, and API responsibilities.
4. **Ostrya-bootup** follows the ordered early-boot path from storage discovery
   and Deployment resolution through Composefs root assembly and root
   transition.
5. **Cross-component specifications** define shared storage, metadata, identity,
   boot, garbage-collection, and locking contracts.
6. **External references** provide the standards and upstream research used to
   inform the design.
7. **Architecture decisions** explain why material project choices were made.
8. **Deferred proposals** preserve historical or future designs that are not
   part of the current accepted baseline and are not implementation commitments.
9. **Validation** tracks requirements, scenarios, acceptance criteria, and
   unresolved work.

For a focused question, use the relevant component or specification document
directly. Its overview page explains the scope and relationships of the files in
that section.

## Terminology

Use [Architecture Terminology](architecture/terminology.md) for shared
definitions and status vocabulary. Component-specific documents may define local
terms where necessary, but must not redefine shared concepts.

## Contributing and reviewing

When proposing a correction, identify the affected requirement or decision,
provide authoritative evidence, and update the canonical document rather than
adding a parallel explanation. Follow the [documentation contribution
guide](contributing.md) and the repository-level [Contributing
Guide](https://github.com/emad1234-msoudi/ostrya-admin/blob/main/CONTRIBUTING.md).
