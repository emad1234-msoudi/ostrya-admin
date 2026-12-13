# Ostrya System Management Architecture

This repository is the public architecture-documentation home for the system
management layer built around the Ostrya repository library and Composefs-based
operating-system images.

The architecture describes two cooperating components:

- **Ostrya-admin** — a Rust library for managing an installation's Sysroot,
  States, Deployments, upgrade and rollback lifecycle, runtime state, boot
  entries, boot artifacts, locking, and garbage collection.
- **Ostrya-bootup** — the boot-time component responsible for resolving the
  selected Deployment and completing the boot and Composefs root-assembly
  process from initramfs through `switch_root`.

The system uses the **Ostrya** library for repository and content operations.
The management architecture orchestrates those capabilities rather than
reimplementing repository internals.

## Repository status

This repository currently contains architecture documentation and design
material. It is not, by itself, evidence that the documented system has been
implemented. The Architecture Design Specification (ADS) is developed
incrementally and remains subject to review.

The documents distinguish confirmed project decisions, normative project
requirements, external requirements, upstream behavior, proposed designs,
and open questions. Decision status, evidence status, and implementation
status are separate; a proposal or open question must not be treated as an
accepted requirement.

## Documentation

The canonical English DocBake entry point is
[`docs/en/index.md`](docs/en/index.md). The approved document taxonomy and
package sequence are recorded in
[`skills/agents/documentation-structure.md`](skills/agents/documentation-structure.md).
The repository uses the authoring rules in
[`skills/docbake-docs/SKILL.md`](skills/docbake-docs/SKILL.md).

## Contributing

Contributions are welcome, including architecture reviews, technical research,
design improvements, missing-scenario reports, prototypes, tests, and
implementation work. A contribution does not need to include code: a
well-supported architecture review or improvement proposal is valuable.

Please read [`CONTRIBUTING.md`](CONTRIBUTING.md) and [`AGENTS.md`](AGENTS.md)
before making substantial changes.

## Architectural authority

Accepted project decisions define Ostrya's intended design. External
standards define their own normative requirements, and upstream projects
define their own APIs and implementation behavior. Project-specific choices
must not be attributed to an external standard, and upstream behavior must
not be claimed without evidence.

The detailed ADS, specifications, and accepted decision records form the
authoritative description of this project's architecture as they are
completed and approved.

## License

This repository is distributed under the MIT License. See [`LICENSE`](LICENSE).
