# Ostrya System Management Architecture

The **Ostrya System Management Architecture** repository contains the Architecture Design Specification (ADS) for the administrative and early-boot management layer built around the [Ostrya repository library](https://github.com/growler/ostrya).

The design defines two cooperating components:

- **Ostrya-admin** — a planned Rust library for managing Sysroots, States, Deployments, upgrades, rollback, boot entries and artifacts, transactions, garbage collection, and recovery.
- **Ostrya-bootup** — a planned early-boot component that resolves the selected Deployment and assembles its Composefs root.

Both components use Ostrya's repository APIs rather than reimplementing repository internals.

## Project status

This repository currently contains architecture documentation, research, design decisions, and validation plans. **Ostrya-admin and Ostrya-bootup are not implemented here yet.** The documented behavior describes the intended design, not an existing implementation.

The architecture draws on Rust, Composefs, Linux initramfs, OverlayFS, and relevant UAPI specifications. libostree serves as a behavioral reference; its checkout, hardlink, and storage assumptions are not automatically applicable to this Composefs-based design.

## Documentation

Follow this reading order:

1. [Reader Guide](docs/en/reader-guide.md) — document structure, authority, maturity, and reading paths.
2. [Introduction](docs/en/introduction.md) — project purpose, responsibilities, and foundations.
3. [System Architecture](docs/en/architecture/overview.md) — system model and component boundaries.
4. [Documentation site](https://emad1234-msoudi.github.io/ostrya-admin/) — complete, navigable ADS.
5. [Contributing to the architecture](docs/en/contributing.md) — documentation and architecture contribution guidance.

Before changing the repository, read [CONTRIBUTING.md](CONTRIBUTING.md) and [AGENTS.md](AGENTS.md) for repository workflow and AI-agent instructions.

## Contributing

Contributions are welcome: architecture reviews, technical research, design improvements, missing-scenario reports, documentation, prototypes, tests, and future implementation work. Code is not required; well-supported research and review are valuable contributions.

Please follow [CONTRIBUTING.md](CONTRIBUTING.md) and [AGENTS.md](AGENTS.md), and review AI-assisted changes before submitting them.

## Architectural authority

Accepted project decisions describe the intended design. External standards define their own normative requirements, while upstream projects define their own APIs and behavior. Keep these sources distinct: project-specific choices must not be presented as standard requirements, and upstream behavior must be supported by evidence.

The ADS, specifications, and accepted decision records are the project's architectural references as they are completed and approved.

## License

Distributed under the [MIT License](LICENSE).
