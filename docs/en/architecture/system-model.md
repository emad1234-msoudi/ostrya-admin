# System Model {#system-model}

## Installation, State, Deployment, and Commit

The architecture distinguishes four concepts:

- **Sysroot** — one installed system's Physical Storage and administrative
  context, managed by one Ostrya-admin instance.
- **State** — an independent OS installation context inside the Sysroot. It
  owns one shared persistent `var/`, one shared persistent `etc/` upper, and
  its Deployment collection.
- **Deployment** — an independently identified prepared system instance
  belonging to one State and referring to an Ostrya Commit.
- **Commit** — immutable repository content managed by Ostrya; it is not a
  Deployment identity.

Multiple Deployments may reference the same Commit. Deployment metadata and
boot-artifact associations are independent, while State-owned `etc/` and
`var/` are shared by all Deployments in that State.

## Physical and logical roots

Physical Storage is the persistent on-disk filesystem containing `state/`,
`boot/`, and `ostrya/repo/`. It is not the final operating-system root.

The Deployment Root is assembled from the selected Commit's Composefs image,
the owning State's persistent `etc/` and `var/`, and the other required
runtime mounts. Physical Storage remains accessible through runtime
`/sysroot`.

## Immutable content and State-owned mutable data

The Composefs image supplies immutable operating-system content. Mutable
configuration and persistent data are attached according to State ownership:

- State-level `etc/` is the OverlayFS upper for the selected image's
  `/usr/etc` lower.
- State-level `var/` is the shared persistent `/var` for all Deployments
  in that State.
- State-level `.etc-work/` is reserved for that State's active `/etc`
  OverlayFS mount.
- Deployment metadata and boot-resource associations identify the selected
  immutable content and its boot artifacts.

No Deployment owns a private `etc/` upper or private `var/`. The full path
mapping is defined by the [State and Deployment Model](state-and-deployment-model.md).

## Durable deployment records and runtime identity

The State's `deployments.toml` records each Deployment's durable management
outcome: ready but not yet successfully booted, successfully booted, or
incomplete because its boot attempt failed or did not complete. This durable
record is distinct from current runtime identity.

The currently Booted Deployment is determined at runtime from Bootup's
`/run/ostrya/` evidence, following the same principle used by libostree.
A mutable `booted = true` field in persistent metadata is not authoritative.
The Deployment selected for the next boot is another independent fact, obtained
through the supported external Boot Manager integration.

## Lifecycle overview

1. Resolve or obtain the target Commit through Ostrya repository APIs.
2. Prepare and validate a Deployment in the target State.
3. Record the prepared Deployment in the State registry when its preparation
   contract is complete.
4. Explicitly activate it for a subsequent boot; preparation alone does not
   change next-boot selection.
5. Reboot and allow the external UEFI Boot Manager to select the entry.
6. Bootup resolves the Deployment, attaches its State-owned `etc/` and
   `var/`, assembles the Composefs root, and performs root transition.
7. Bootup publishes current Booted identity under `/run/ostrya/` after the
   successful root transition and records the durable boot outcome.
8. Preserve all resources required by the running, next-boot, retained, pinned,
   and recoverable Deployments.

The lifecycle has a small set of durable deployment outcomes; runtime facts
such as currently Booted are not persisted as if they were durable lifecycle
states. Transaction mechanics remain implementation-defined within the
published contracts.

## Rollback

Rollback selects a previously retained Deployment for a subsequent boot. It
does not reverse repository history or replace the running root in place.
Because `etc/` and `var/` belong to the State, rollback changes the
immutable Root/Commit only; it preserves the State's mutable configuration and
persistent data.

## Authority and maturity

The terms **must**, **must not**, and **required** express normative project
requirements only in accepted architecture or specifications. Each document
distinguishes owner-confirmed decisions, external requirements, verified
upstream behavior, proposals, and unresolved matters. A committed proposal does
not become a project requirement merely by being present.
