# Ostrya System Management Architecture

**Ostrya System Management Architecture** is the architecture and design
specification for the administrative and boot-time management layer around the
[Ostrya repository library](https://github.com/growler/ostrya).

Its central component, **Ostrya-admin**, is planned as a Rust library that
provides system-management capabilities for Ostrya, comparable in scope to the
administrative role of libostree in OSTree-based systems. It defines the
management of Sysroots, States, Deployments, upgrades, next-boot activation,
rollback, runtime protection, boot entries and artifacts, transactions, garbage
collection, and recovery.

The architecture also defines **Ostrya-bootup**, a cooperating early-boot
component that resolves the selected Deployment and assembles its Composefs
root. Ostrya-admin and Ostrya-bootup use the Ostrya repository library rather
than reimplementing its repository internals.

## Project status

This repository currently contains the Architecture Design Specification (ADS),
research, architecture decisions, and validation plans. **Ostrya-admin and
Ostrya-bootup are not implemented here yet.** The documents describe intended
design and must not be read as evidence of implemented or tested behavior.

The architecture combines Rust, Ostrya's repository APIs, Composefs, Linux
initramfs and OverlayFS, and relevant UAPI filesystem and boot specifications.
It uses libostree as a behavioral reference, not as an implementation template:
OSTree checkout, hardlink, and storage assumptions are not automatically
applicable to the Composefs-based model.

## Start here

1. [Read the project introduction](docs/en/introduction.md) for purpose,
   responsibilities, problems addressed, and architectural foundations.
2. [Use the Reader Guide](docs/en/reader-guide.md) to navigate the ADS and
   understand its authority, maturity, and reading paths.
3. [Open the System Architecture](docs/en/architecture/overview.md) for the
   system-wide model and component boundaries.
4. [Open the documentation
   site](https://emad1234-msoudi.github.io/ostrya-admin/) for the complete,
   navigable Architecture Design Specification.
5. [Contribute to the architecture](docs/en/contributing.md) for the
   documentation-specific contribution path.

Before making repository changes, also read [CONTRIBUTING.md](CONTRIBUTING.md)
for GitHub workflow rules and [AGENTS.md](AGENTS.md) for repository-wide
AI-agent instructions.

## Contributing

Contributions are welcome, including architecture reviews, technical research,
design improvements, missing-scenario reports, documentation, prototypes, tests,
and future implementation work. Code is not required: a well-supported review or
research contribution is valuable.

Please read [CONTRIBUTING.md](CONTRIBUTING.md) and [AGENTS.md](AGENTS.md) before
making substantial changes. AI-assisted contributions are welcome when the agent
is given the complete project context and the contributor reviews the resulting
work.

## Architectural authority

Accepted project decisions define Ostrya's intended design. External standards
define their own normative requirements, and upstream projects define their own
APIs and implementation behavior. Project-specific choices must not be
attributed to an external standard, and upstream behavior must not be claimed
without evidence.

The detailed ADS, specifications, and accepted decision records form the
authoritative description of this project's architecture as they are completed
and approved.

## License

This repository is distributed under the MIT License. See [LICENSE](LICENSE).
