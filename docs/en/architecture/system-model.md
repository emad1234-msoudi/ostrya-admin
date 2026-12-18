# System Model {#system-model}

## Installation, State, Deployment, and Commit

The architecture distinguishes four related concepts:

- **Installation / Sysroot** — the managed system-storage context operated by an
  Ostrya-admin instance.
- **State** — an independent operating-system installation context within the
  Sysroot, with its own persistent `var/` and its own Deployments.
- **Deployment** — an independently identified prepared system instance
  belonging to one State and referring to an Ostrya Commit.
- **Commit** — immutable repository content managed by Ostrya. A Commit is not
  itself a Deployment identity.

Multiple Deployments may reference the same Commit. A Deployment can have
independent metadata, configuration state, boot-artifact associations, and
lifecycle status even when its Commit reference matches another Deployment.

## Physical and logical roots

**Physical Storage** is the on-disk filesystem area containing management data
and the repository. It is not the final operating-system root.

**Logical Root** or **Deployment Root** is the runtime root assembled from the
Composefs image associated with the selected Deployment, together with the
required runtime mounts and configuration overlays.

The term **Sysroot** is used for the management context and its access to
Physical Storage. At runtime, the Physical Storage is intended to remain
accessible through the system's `/sysroot` mount arrangement. The exact mount
topology and flags are a subject of the storage specification.

## Immutable content and mutable state

The Composefs image supplies the immutable operating-system content. Mutable
state is stored separately and attached according to explicit ownership:

- State-level persistent `var/` and `etc/` are shared among Deployments in that
  State.
- Each State has a `.etc-work/` directory reserved as the OverlayFS work
  directory for that State's active `/etc` overlay. It must reside on the same
  filesystem as the State's `etc/` upper.
- Each State has a `deployments.toml` registry for Deployment membership and
  durable boot outcomes; current Booted identity remains runtime data under
  `/run/ostrya/`.
- Administrative metadata and repository data remain in Physical Storage.

The supported persistent-path profile is defined in the [Storage Layout
Specification](../specifications/storage-layout.md#state-var-and-fhs-path-mapping)
and informed by the [libostree filesystem mapping
reference](../references/libostree.md). This high-level model does not repeat
those path and symlink details.

## Boot selection versus runtime identity

The Deployment selected by the boot chain for the current boot is not the same
concept as the Deployment selected for a future boot.

Ostrya-admin must be able to distinguish at least:

- the Deployment currently backing the running system;
- the Deployment configured or selected for the next boot;
- Deployments retained for rollback or policy reasons;
- Deployments being created or modified by an in-progress operation.

A persisted mutable flag in `deploy.toml` or the State registry is not
authoritative evidence that a Deployment is currently booted. Runtime identity
must be established using the agreed boot-time and runtime evidence contract.

## Lifecycle overview

The normal administrative lifecycle is conceptually:

1. Resolve or obtain a Commit using Ostrya repository APIs.
2. Create and prepare a new Deployment in a State.
3. Validate that the Deployment and all required resources are complete.
4. Optionally select it for a subsequent boot as a separate operation.
5. Reboot and allow the UEFI boot chain to select the intended entry.
6. Let Ostrya-bootup assemble that Deployment's Composefs root.
7. Preserve the booted Deployment and all resources required by the running
   system.
8. Retain, pin, or remove older Deployments according to explicit policy.

The exact transaction boundaries, ordering, failure handling, and reconciliation
behavior are not defined by this overview.

## Rollback

Rollback is an administrative selection of a previously retained Deployment for
a subsequent boot. Ostrya-bootup does not need to know whether the selected
Deployment represents an upgrade, rollback, or initial boot. It assembles the
Deployment identified by the boot contract.

The running root is not replaced in place. The user-visible transition to
another Deployment occurs after reboot.

## Terminology and document status

The terms **must**, **must not**, and **required** express normative project
requirements when used in an accepted architecture or specification. **Should**
expresses a recommendation only when explicitly identified as such. **May**
expresses permission or an optional behavior.

Each document must distinguish owner-confirmed decisions, external requirements,
verified upstream behavior, proposals, and open questions. A proposal does not
become an accepted project decision merely by appearing in a committed draft.
