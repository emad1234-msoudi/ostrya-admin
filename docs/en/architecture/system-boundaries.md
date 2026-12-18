# System Components and Responsibility Boundaries {#system-boundaries}

## Component model

Ostrya's system-management architecture separates repository operations,
installation administration, boot-time root assembly, and external firmware and
external UEFI Boot Manager responsibilities.

Figure: Primary component relationships {#primary-component-relationships}

```mermaid
flowchart TB
    Admin["Ostrya-admin<br/>Rust management library"]
    Bootup["Ostrya-bootup<br/>Initramfs boot and root assembly"]
    Repo["Ostrya<br/>Repository and content library"]
    Firmware["UEFI firmware"]
    Loader["External UEFI bootloader"]
    Storage["Physical Storage, ESP and boot filesystems"]

    Admin -->|"repository APIs"| Repo
    Bootup -->|"commit and image resolution APIs"| Repo
    Admin -->|"Sysroot, State, Deployment, BLS and artifact management"| Storage
    Bootup -->|"discover, validate and assemble"| Storage
    Firmware --> Loader
    Loader -->|"loads selected boot artifacts"| Bootup
```

The diagram expresses ownership and interaction at a high level. It is not a
complete boot sequence or a substitute for the detailed interface specification.

## Ostrya repository library

Ostrya owns repository-level mechanisms and data, including repository objects,
commits, supported remote and transfer operations, verification, and
Composefs-related image content exposed by its APIs.

Ostrya-admin orchestrates higher-level workflows such as upgrade and Deployment
preparation, but must use Ostrya for repository operations rather than
duplicating repository internals.

Ostrya-bootup uses the supported Ostrya interfaces required to resolve the
selected Deployment's Commit and Composefs image. The implementation must follow
the actual representation at the selected Ostrya revision; it must not assume
that an image is always a regular file at a fixed path inside the Commit tree.

The API baseline identified for initial research is Ostrya 0.20.0 at commit
[`43fe5f7960e47e66d665738fbd5e8c69dc701d0e`](https://github.com/growler/ostrya/commit/43fe5f7960e47e66d665738fbd5e8c69dc701d0e).
Specific API claims still require verification against that revision.

## Ostrya-admin

Ostrya-admin is a reusable Rust library for managing one Sysroot context per
library instance. It is not a command-line application and is not defined as a
permanently running service. A CLI, graphical utility, installer, or other front
end may consume the library.

Ostrya-admin owns:

- initializing, opening, inspecting, validating, and managing a Sysroot;
- supporting both offline and online management contexts;
- creating, inspecting, and removing States;
- creating, preparing, activating for a future boot, retaining, and removing
  Deployments;
- orchestrating upgrades by using Ostrya repository APIs;
- selecting a retained Deployment for rollback on a subsequent boot;
- identifying the Deployment backing the currently running system;
- runtime-sensitive management and protection of booted resources;
- Sysroot-scoped locking, transaction coordination, and recovery;
- creating, updating, and removing project BLS Type #1 entries;
- managing conventional Kernel and Initramfs artifacts associated with
  Deployments;
- reference-aware Deployment and boot-artifact garbage collection.

Ostrya-admin does not execute the initramfs root-assembly process. It must not
install, build, replace, patch, or modify the external bootloader binary or its
private configuration.

## Ostrya-bootup

Ostrya-bootup owns the complete project-controlled boot-time process, from the
initramfs environment through successful root assembly and `switch_root`.

Its responsibilities include discovering and validating the required Physical
Storage, resolving the Deployment selected for this boot, checking its metadata
and references, resolving the associated Commit and Composefs image through
Ostrya, preparing the final root mounts, attaching the State's persistent data,
assembling the State-scoped `/etc` view, and performing the root transition.

Ostrya-bootup does not create or delete Deployments as an administrative
operation. It does not own upgrade policy, rollback selection, retention,
pinning, or garbage collection.

For this architecture, boot success is reached when Ostrya-bootup has completed
its required boot procedure and root assembly, including the root transition. It
is not a health verdict for services that start later in userspace.

## External UEFI firmware and bootloader

The current supported firmware model is UEFI only. Legacy BIOS and CSM boot are
outside the current support scope.

The external bootloader is not installed, built, updated, or internally
configured by either Ostrya-admin or Ostrya-bootup. The project does, however,
manage its own boot entries and deployment-associated boot artifacts according
to the applicable UAPI contracts.

A compatible bootloader may be systemd-boot, the proposed Visor project, or
another implementation. Compatibility must be demonstrated against the required
BLS and artifact behavior; it must not be inferred from a product name or from
partial standards support.

## Responsibility allocation

Table: Primary responsibility allocation {#responsibility-allocation-table}

| Concern                                              | Ostrya                              | Ostrya-admin                  | Ostrya-bootup                 | External |
| ---------------------------------------------------- | ----------------------------------- | ----------------------------- | ----------------------------- | -------- |
| Repository objects and commits                       | Owns                                | Uses API                      | Uses API                      |          |
| Remote and content transfer                          | Provides APIs                       | Orchestrates                  |                               |          |
| Sysroot lifecycle                                    |                                     | Owns                          | Consumes boot context         |          |
| State and Deployment lifecycle                       |                                     | Owns                          | Resolves selected Deployment  |          |
| Upgrade orchestration                                | Repository primitives               | Owns                          |                               |          |
| Rollback selection                                   |                                     | Owns                          | Boots selected result         |          |
| Booted Deployment management                         |                                     | Owns detection and protection | Supplies boot result contract |          |
| BLS entry lifecycle                                  |                                     | Owns                          |                               |          |
| Conventional Kernel and Initramfs artifact lifecycle |                                     | Owns                          | Consumes through boot chain   |          |
| Deployment and artifact GC                           | Repository primitives as applicable | Owns system-level GC          |                               |          |
| Boot-time Deployment resolution                      | Provides content                    | Defines metadata contract     | Owns                          |          |
| Composefs root assembly                              | Provides image content              |                               | Owns                          |          |
| Root transition                                      |                                     |                               | Owns                          |          |
| Bootloader installation and binary                   |                                     |                               |                               | Owns     |
| Bootloader-private configuration                     |                                     |                               |                               | Owns     |

## Boundary invariants

- Repository object semantics remain in Ostrya.
- System installation lifecycle policy remains in Ostrya-admin.
- The selected Deployment's boot-time resolution and root assembly remain in
  Ostrya-bootup.
- The external bootloader remains externally owned.
- BLS entry and project artifact management do not imply bootloader installation
  or ownership.
- A component may expose a contract to another component without taking over
  that component's responsibilities.
