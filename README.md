# Ostrya System Management Architecture

This repository is the architecture and design documentation for the Ostrya
system-management project.

Its purpose is to define, review, and progressively specify the architecture
of two cooperating components:

- **Ostrya-admin** — a Rust library for managing an installed system's
  physical storage, states, deployments, upgrades, boot entries, boot
  artifacts, runtime state, locking, and garbage collection.
- **Ostrya-bootup** — the boot-time component responsible for resolving the
  selected deployment and assembling the final Composefs-based root
  filesystem before transferring control to it.

The project builds on the repository and image capabilities provided by the
[Ostrya library](https://github.com/growler/ostrya). It does not intend to
reimplement repository storage or object management unnecessarily.

## Project status

**This repository is currently the architecture documentation home for the
project.** It is not yet a complete implementation, and the documents must not
be interpreted as evidence that every described capability already exists in
working code.

The architecture is being specified incrementally. Confirmed decisions,
proposals, externally defined requirements, implementation notes, and
unresolved questions must remain distinguishable throughout the documentation.

The initial documentation establishes the project purpose, scope, component
boundaries, design principles, and terminology. Detailed subsystem
specifications will be added in reviewed stages.

## Documentation

The primary English architecture document is maintained under
[`docs/en/index.md`](docs/en/index.md) and assembled with
[DocBake](https://github.com/docbake/docbake).

The documentation is organized so that individual specifications can be
reviewed and revised independently, while the root document assembles them
into a coherent architecture.

## Contributing

Contributions are welcome. We welcome:

- Architecture reviews and design feedback.
- Corrections to technical claims and standards references.
- Suggestions that improve correctness, safety, clarity, or maintainability.
- Identification of missing requirements, edge cases, and failure scenarios.
- Documentation improvements.
- Implementation work that follows the reviewed architecture.
- Prototypes and experiments that provide evidence for or against a design.

Please read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting a change.
For substantial architectural changes, explain the problem, rationale,
alternatives, compatibility impact, and relevant references.

A proposal or discussion is welcome even when it is not accompanied by code.
No contribution is assumed to be accepted until it has been reviewed.

## Important distinction

This repository documents the intended architecture. The authoritative
behavior of external projects and standards remains defined by their own
documentation and specifications. Where this project makes a deliberate
architectural choice, that choice must be identified as a project decision
rather than attributed to an external standard.

## License

This repository is distributed under the MIT License. See [LICENSE](LICENSE).
