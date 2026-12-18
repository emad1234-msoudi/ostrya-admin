# Upgrade Management {#upgrade-management}

## Purpose

Upgrade is the workflow by which Ostrya-admin obtains or resolves a newer or
otherwise selected Commit through the Ostrya library and prepares a new
Deployment that references that Commit.

Ostrya-admin owns the system-level workflow. Ostrya owns repository-level
transfer, object storage, commit operations, and verification primitives exposed
by its APIs.

An upgrade does not modify the currently running Deployment in place. It
prepares another Deployment and leaves activation as a separate explicit
operation.

## Upgrade phases

The conceptual workflow is divided into independently observable phases:

1. **Resolve target:** determine the intended remote/ref or explicit Commit
   according to caller policy.
2. **Acquire content:** use Ostrya's supported pull or local repository
   operations to obtain the Commit and required repository objects.
3. **Verify content:** apply the repository and trust checks required by the
   installation's policy.
4. **Resolve image:** verify that the Commit has a resolvable Composefs image
   using Ostrya's Composefs image interfaces.
5. **Prepare Deployment:** create a new Deployment referencing the resolved
   Commit, allocate its identity, and associate required boot artifacts. The
   Deployment uses the existing State-owned `etc/` and `var/`; no
   Deployment-specific `etc/` copy or merge occurs.
6. **Validate readiness:** ensure all resources required for the Deployment's
   boot path are present and consistent.
7. **Publish:** expose the new Deployment as prepared and inactive.
8. **Optional activation:** a separate caller-requested operation selects it for
   a subsequent boot.

The exact sequence of repository fetch and image resolution depends on Ostrya's
actual API contract. The library must not assume that the Composefs image is
always a regular file inside the Commit tree.

## Ostrya repository integration

Ostrya-admin must use the Ostrya Rust library for repository operations rather
than reimplementing them. The identified research baseline is Ostrya 0.20.0 at
commit `43fe5f7960e47e66d665738fbd5e8c69dc701d0e`.

At that revision, the public crate documentation describes repository entry
points including `Repo::open`, `Repo::resolve_rev`, `Repo::pull`, local pull
operations, repository transactions, commit access, and Composefs support. The
Composefs module documents `Repo::open_composefs_image` and the relationship
between a tree Commit and its Composefs image Commit/attachment.

These are verified names in the identified Ostrya source baseline, not yet a
complete Admin integration API. The exact call sequence, enabled Cargo features,
runtime backend, trust configuration, cancellation behavior, and image mount
handoff must be recorded in the dedicated Ostrya reference and cross-component
specifications.

Primary source references:
- [Ostrya 0.20.0 crate
  README](https://github.com/growler/ostrya/blob/43fe5f7960e47e66d665738fbd5e8c69dc701d0e/crates/ostrya/README.md)
- [Ostrya public crate
  root](https://github.com/growler/ostrya/blob/43fe5f7960e47e66d665738fbd5e8c69dc701d0e/crates/ostrya/src/lib.rs)
- [Ostrya Composefs
  implementation](https://github.com/growler/ostrya/blob/43fe5f7960e47e66d665738fbd5e8c69dc701d0e/crates/ostrya/src/composefs.rs)
- [Ostrya repository
  implementation](https://github.com/growler/ostrya/blob/43fe5f7960e47e66d665738fbd5e8c69dc701d0e/crates/ostrya/src/repo.rs)

## Upgrade source and policy

The source of an upgrade may be a configured remote/ref, a locally available
Commit, or another supported repository source. The policy for selecting that
source is not finalized here.

The final design must specify how a State or Deployment records its update
source, whether an upgrade inherits source configuration from an earlier
Deployment, how a caller selects an explicit Commit, and how the library
distinguishes an ordinary upgrade from an intentional downgrade or rebase.

An update source must not be confused with Deployment identity. A Deployment's
Commit reference is immutable for that Deployment; changing the target Commit
creates another Deployment.

## Trust and downgrade handling

Upgrade must not treat successful transfer as proof of trust. Repository
verification, remote trust, signatures, and any anti-rollback policy must be
applied according to the repository's verified capabilities and the installation
security policy.

A timestamp-only comparison is not automatically a complete anti-rollback
mechanism. The final policy must identify the trusted metadata and attacker
model. Explicitly requested downgrades may be allowed only through a clearly
defined caller policy and must remain distinguishable in audit/recovery
information.

## Failure behavior

If acquisition, verification, image resolution, artifact preparation, or
Deployment publication fails, the current running Deployment and current
next-boot selection must remain unchanged.

Downloaded but unreferenced repository content may remain temporarily. Ostrya's
repository maintenance and Ostrya-admin's system-level reference policy must
coordinate cleanup; Admin must not manually delete repository objects.

A failed upgrade must report which phase failed and whether the operation left
recoverable staged data. It must not report a prepared Deployment unless the
readiness invariant is satisfied.

## Staging terminology

In this architecture, **prepared but inactive** means a complete Deployment
exists but has not been selected for the next boot. This is an explicit
owner-confirmed capability.

Do not conflate this with libostree's specialized staged-deployment mechanism.
In libostree, staging can defer finalization work such as configuration merge
and bootloader update until shutdown/reboot. Ostrya's selected design uses one persistent `etc/` upper per
State, shared by its Deployments, and separates preparation from activation.
A separate deferred-finalization mode is not currently an accepted requirement.

## libostree comparison

libostree's `OstreeSysrootUpgrader` provides a higher-level workflow around an
origin, remote pull, and deployment. The `ostree admin upgrade` implementation
distinguishes pull-only and deploy-only modes, supports explicit commit override
and downgrade-related options, and may request staged deployment behavior.

Ostrya adopts the broad separation between repository acquisition and system
Deployment preparation. It delegates repository transfer to Ostrya and defines
its own Deployment preparation, Composefs image resolution, boot-artifact
association, and separate activation step. It does not automatically adopt
OSTree origin files, refspec rules, timestamp policy, or staged-finalization
behavior.

Primary references:
- [OSTree upgrade
  implementation](https://github.com/ostreedev/ostree/blob/main/src/ostree/ot-admin-builtin-upgrade.c)
- [OSTree Simple Upgrade
  API](https://ostreedev.github.io/ostree/reference/ostree-Simple-upgrade-class.html)
- [OSTree deployment
  documentation](https://github.com/ostreedev/ostree/blob/main/docs/deployment.md)

## Open questions

- What is the canonical update-source model: State-level, Deployment-level, or
  caller-supplied?
- Which Ostrya verification modes and trust configuration are mandatory for
  system upgrades?
- What anti-rollback policy is required, and how are intentional downgrades
  authorized?
- Which Cargo features and runtime backend are selected for the Admin
  integration?
- How are transfer progress and cancellation exposed through the library API?
- How are repository objects retained while a Deployment is being prepared but
  not yet published?
