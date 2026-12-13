# System Model {#system-model}

## Purpose

This document defines the shared conceptual model used by Ostrya-admin and
Ostrya-bootup. It distinguishes physical installation storage, States,
Deployments, repository content, boot artifacts, and the runtime root.

## System objects

An installation consists of a Physical Storage area, one Ostrya repository,
one or more States, and one or more Deployments. Each Deployment refers to an
Ostrya Commit. The Commit's Composefs image is resolved through Ostrya's
supported representation and APIs.

Multiple Deployments may refer to the same Commit. Deployment identity is
therefore independent of Commit identity.

```mermaid
flowchart TD
    PS["Physical Storage / Sysroot"]
    Repo["Ostrya Repository"]
    S1["State A"]
    S2["State B"]
    D1["Deployment A1"]
    D2["Deployment A2"]
    D3["Deployment B1"]
    C1["Commit X"]
    C2["Commit Y"]
    I1["Composefs Image X"]
    I2["Composefs Image Y"]
    PS --> Repo
    PS --> S1
    PS --> S2
    S1 --> D1
    S1 --> D2
    S2 --> D3
    D1 --> C1
    D2 --> C1
    D3 --> C2
    C1 --> I1
    C2 --> I2
```

## Physical Storage and runtime root

The agreed conceptual on-disk top-level layout is:

```text
<physical-storage>/
├── boot/
├── state/
└── ostrya/
    └── repo/
```

This is a persistent physical layout, not a temporary directory tree
invented only during boot. The final runtime root is assembled from the
selected Deployment's Composefs image. Physical Storage is distinct from
that logical root.

The intended runtime model keeps Physical Storage accessible at `/sysroot`
after the root transition. The precise mount graph and read/write policy
remain specified separately.

## State

A State is an independent operating-system installation context. It owns a
Deployment collection and exactly one persistent `var/` directory shared
by all Deployments in that State. Different States never share this
directory. A State may exist without any Deployment.

Removing a State is destructive: its Deployments and State-owned persistent
data are removed only after booted, selected, pinned, retained, and
transactional references have been checked.

## Deployment

A Deployment is a first-class administrative object with a unique ID within
the Sysroot. It references one Ostrya Commit and owns its own metadata and
configuration state. Multiple Deployments may reference one Commit.

Each Deployment has a `deploy.toml` file and its own `etc/` upper
directory. The ID format, directory naming, metadata schema, and uniqueness
scope are not yet finalized.

## Writable state ownership

| Resource | Owner | Sharing rule |
| -------- | ----- | ------------ |
| Immutable root content | Ostrya Commit / image | Shared when referenced |
| `etc/` upper | Deployment | Private to one Deployment |
| `var/` | State | Shared within one State only |
| `/run/etc-work` | Runtime boot assembly | Temporary |
| UKI and PE Addon | Artifact identity | Shared only when compatible |

The image's `/usr/etc` is the OverlayFS lower directory. The Deployment's
`etc/` is its upper directory. The work directory is created at
`/run/etc-work` during boot.

## Runtime identity and selection

The boot chain communicates a Deployment ID to Ostrya-bootup through a
project-defined kernel command-line parameter. The current example is
`rd.ostrya.deployment=<id>`; its exact spelling remains unresolved.

The booted Deployment is a runtime fact. It is distinct from the Deployment
selected for the next boot and must not be stored as a mutable
`booted=true` field in `deploy.toml`.

## Lifecycle vocabulary

A Deployment may be created, prepared, selectable, selected for a future
boot, booted, retained, pinned, or removed. These labels describe lifecycle
concepts; the persistent state machine and exact transitions require a
dedicated specification.

Preparation does not activate a Deployment. Switching to another
Deployment requires rebooting and selecting the intended boot entry.

## References

The State and shared-`/var` concept is informed by the
[OSTree deployment model](https://github.com/ostreedev/ostree/blob/main/docs/deployment.md).
Ostrya deliberately uses its own Commit and Composefs image representation;
see the [Ostrya repository](https://github.com/growler/ostrya) and
[Composefs image commit format](https://github.com/growler/ostrya/blob/main/docs/en/format/extensions/composefs-image-commit.md).

## Open items

- Exact State and Deployment directory hierarchy and ID formats.
- State metadata and repository binding.
- Exact command-line key and parsing contract.
- Physical Storage mount topology and runtime permissions.
- Composefs image resolution API and verification policy.
- Persistent path mapping for `/home`, `/root`, `/opt`, and `/var`.
