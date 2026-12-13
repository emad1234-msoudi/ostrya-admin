# System Components and Responsibility Boundaries {#system-boundaries}

## Component map

The architecture has three primary software responsibilities. Their
interfaces must be explicit so that repository management, installation
management, and boot-time root assembly do not become entangled.

Figure: Primary component responsibilities {#component-boundaries-diagram}

```mermaid
flowchart TB
    Admin["Ostrya-admin<br/>Rust management library"]
    Bootup["Ostrya-bootup<br/>Boot-time root assembly"]
    Repo["Ostrya<br/>Repository and content library"]
    Firmware["UEFI firmware"]
    Loader["External bootloader"]
    Storage["Physical storage and boot filesystems"]

    Admin -->|"repository operations and content queries"| Repo
    Bootup -->|"resolve commit and Composefs image"| Repo
    Admin -->|"manage installation metadata, BLS entries and artifacts"| Storage
    Bootup -->|"discover storage and assemble selected root"| Storage
    Firmware --> Loader
    Loader -->|"loads selected boot artifacts"| Bootup
```

The diagram is a responsibility overview, not a complete execution sequence
or a specification of the bootloader-to-kernel interface.

## Ostrya

Ostrya owns repository-level functionality. Its responsibilities include
repository objects, commits, supported remote and transfer operations,
verification, and Composefs-related image content exposed by its APIs.

Ostrya-admin may orchestrate higher-level upgrade and deployment workflows,
but repository transfer and object-store semantics remain the responsibility
of Ostrya. Ostrya-bootup consumes the repository interfaces needed to resolve
the selected deployment's commit and image.

The exact API surface must be verified against the pinned Ostrya source
revision before detailed API documentation is written.

## Ostrya-admin

Ostrya-admin is a reusable Rust library for system installation management.
It is not a CLI and it is not a permanently running service by definition.
Applications may build command-line tools or other front ends on top of its
public API.

One library instance manages one Sysroot context. Managing multiple
independent Sysroots concurrently is not a requirement for a single instance;
callers may create separate instances for separate Sysroots if supported by
the eventual API and resource model.

Ostrya-admin is responsible for:

- Offline management of an installation that is not currently booted.
- Online management of the running installation.
- Physical-storage and Sysroot administration.
- State and Deployment lifecycle.
- Upgrade orchestration using Ostrya APIs.
- Preparing deployments independently from selecting them for the next boot.
- Runtime identification of the booted deployment.
- Locking and coordination of management operations.
- BLS entry management and deployment-to-entry associations.
- UKI and PE Addon artifact management.
- Deployment and artifact garbage collection.
- Protection of booted and otherwise retained resources from unsafe cleanup.

Ostrya-admin does not execute the boot-time root assembly procedure and does
not install, build, or modify the bootloader itself.

## Ostrya-bootup

Ostrya-bootup is the component responsible for the project-controlled boot
flow after the external boot chain has loaded the required kernel and
initramfs environment.

It resolves the selected deployment, validates the necessary metadata and
references, accesses the matching Composefs image, prepares the runtime
mounts, and performs the root transition.

Ostrya-bootup does not create or remove deployments as an administrative
lifecycle operation. It does not decide upgrade policy, perform rollback
selection policy, manage deployment retention, or run deployment GC.

Its boot-success result is scoped to completion of its own boot and root
assembly procedure. It is not a general health verdict for all services in
the final userspace.

## External UEFI boot chain

The current architecture targets UEFI only. The firmware and the selected
external bootloader are outside the implementation ownership of Ostrya.

Ostrya-admin manages the project's boot entries and deployment-associated
boot artifacts using the applicable UAPI Boot Loader Specification
interfaces. It must not install or modify the bootloader binary or its
private configuration.

A bootloader is a compatible integration target only if it actually
implements the relevant standard behavior and can consume the artifact
arrangement required by the project. Standards compliance and integration
compatibility must be verified rather than assumed.

## Responsibility matrix

Table: Primary responsibility allocation {#responsibility-matrix}

| Responsibility | Ostrya | Ostrya-admin | Ostrya-bootup | External |
| -------------- | ------- | ------------ | ------------- | -------- |
| Repository objects and commits | Primary | Uses API | Uses API | |
| Remote transfer and fetch | Primary API | Orchestrates | | |
| State and Deployment lifecycle | | Primary | | |
| Upgrade orchestration | Repository primitives | Primary | | |
| Booted deployment detection | | Primary | Reports boot result as specified | |
| BLS entry lifecycle | | Primary | | |
| UKI and PE Addon lifecycle | | Primary | Consumes through boot chain | |
| Deployment and artifact GC | | Primary | | |
| Boot-time deployment resolution | Provides repository data | Defines metadata contract | Primary | |
| Composefs root assembly | Provides image data | | Primary | |
| `switch_root` | | | Primary | |
| Bootloader installation and binary | | | | Primary |
| Bootloader private configuration | | | | Primary |

## Boundary rule

When an operation crosses component boundaries, the component that owns the
policy must remain distinct from the component that performs the mechanism.
For example, Ostrya-admin may prepare and activate a deployment for a future
boot, while Ostrya-bootup performs the boot-time resolution and root
assembly for whichever deployment the boot chain selected.
