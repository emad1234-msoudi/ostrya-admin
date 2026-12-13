# Administrative Operations and Deployment Lifecycle {#admin-operations}

## Ownership

Ostrya-admin owns administrative policy and orchestration for State and
Deployment lifecycle. Ostrya owns repository transfer and object semantics.
Ostrya-bootup resolves the Deployment selected by the boot chain and
assembles its runtime root.

## State operations

The library must support creating, listing, inspecting, validating, and
removing States. Each State owns one persistent `var/` shared by its
Deployments. State creation may precede Deployment creation.

State removal is destructive. It requires explicit caller intent and proof
that no booted, selected, pinned, retained, or transaction-referenced
Deployment depends on the State. Ordinary GC must not silently delete an
empty State's persistent data.

## Deployment operations

Ostrya-admin must support listing, inspection, creation, preparation,
activation for a future boot, pinning, unpinning, retention, removal, and
recovery of incomplete lifecycle operations. These operations must work
online and offline where the required target resources and evidence exist.

## Preparation is not activation

A prepared Deployment has completed the defined preparation contract.
Preparation does not make it the next-boot target. Activation is a separate,
explicit operation that changes the intended subsequent-boot selection.

Neither preparation nor activation replaces the currently running root.
Entering another Deployment requires reboot and selection by the boot chain.

## Creation and preparation workflow

The conceptual workflow is:

1. Validate Sysroot and State.
2. Resolve and verify the requested Ostrya Commit.
3. Resolve its Composefs image through supported Ostrya APIs.
4. Allocate a unique Deployment ID and staging location.
5. Write `deploy.toml`.
6. Initialize the private `etc/` upper by copying from the designated
   source Deployment under the configuration-copy contract.
7. Associate the required Kernel UKI and Initramfs PE Addon.
8. Create and validate the UAPI boot entry when required by the preparation
   contract.
9. Validate all references and required boot resources.
10. Publish the Deployment as prepared at the transaction commit point.

The exact ordering and whether BLS entry publication is part of Prepared
remain to be specified. A Deployment must not be described as bootable if
required artifacts or entry references are absent.

## Upgrade

Upgrade is an Ostrya-admin workflow that uses Ostrya's repository APIs:

1. Resolve the requested remote/ref or target Commit.
2. Invoke Ostrya's supported fetch/pull or equivalent operation.
3. Verify availability and integrity of the required Commit/content.
4. Prepare a new Deployment referencing that Commit.
5. Leave next-boot selection unchanged unless activation is explicitly
   requested as a separate step.

Exact Ostrya API calls, remote configuration, ref resolution, signature
policy, and transfer options must be checked against the pinned Ostrya
revision. Ostrya-admin must not reimplement repository transfer.

A convenience API may compose preparation and activation, but its contract
must make both stages explicit and retain the ability to prepare only.

## Rollback

Rollback selects an earlier retained Deployment for a subsequent boot. It
does not rewrite the running Deployment or alter its Commit. Ostrya-bootup
uses the same root-assembly path for any selected Deployment; it does not
need rollback-specific behavior.

Rollback validates candidate metadata, Commit/image, and boot artifacts,
then activates the selected candidate. A reboot is required to enter it.
Candidate ordering, automatic fallback, and retention policy remain separate
decisions.

## Lifecycle labels

| Label | Meaning |
| ----- | ------- |
| Created | Identity and initial metadata exist. |
| Preparing | Required resources are being constructed. |
| Prepared | Preparation reached its defined commit point. |
| Selected | Intended target for a subsequent boot. |
| Booted | Currently backing the running system, based on runtime evidence. |
| Pinned | Explicitly protected from ordinary cleanup. |
| Retained | Kept by rollback/recovery policy. |
| Removal pending | Removal started but is not reconciled. |
| Removed | No longer a managed Deployment. |

These are conceptual labels. They are not necessarily mutually exclusive:
a Deployment may be booted and pinned, or selected and retained.

## Pinning and retention

Explicit pinning must be distinguished from policy-driven retention and
mandatory protection of booted/selected Deployments. Exact APIs, retention
limits, and low-storage behavior remain unresolved.

## Removal

A Deployment may be removed only after proving that it is not booted,
selected for next boot, pinned, retained, or referenced by an active
transaction. Removal deletes its metadata and private `etc/` upper and
detaches its BLS association. Shared Commits, Composefs objects, UKIs, and
Addons are reclaimed only by reference-aware GC.

## Runtime inspection

Status APIs must distinguish the booted Deployment, next-boot selection,
prepared Deployments, pins, retention, invalid/incomplete Deployments,
outstanding transactions, and recovery requirements. Booted identity must
come from runtime evidence, never a mutable `booted=true` field in
`deploy.toml`.

## libostree references

The behavior is informed by:
- [Deployment documentation](https://github.com/ostreedev/ostree/blob/main/docs/deployment.md)
- [ostree-admin-deploy](https://ostree.readthedocs.io/en/latest/man/ostree-admin-deploy.html)
- [ostree-admin-upgrade](https://ostree.readthedocs.io/en/latest/man/ostree-admin-upgrade.html)
- [ostree-admin-status](https://ostree.readthedocs.io/en/latest/man/ostree-admin-status.html)
- [ostree-admin-pin](https://ostree.readthedocs.io/en/latest/man/ostree-admin-pin.html)
- [ostree-admin-cleanup](https://ostree.readthedocs.io/en/latest/man/ostree-admin-cleanup.html)

These are behavioral references, not API or on-disk compatibility claims.

## Open decisions

- Exact lifecycle state machine and metadata representation.
- Source Deployment selection for `etc/` initialization.
- Required artifacts/entry for Prepared.
- Remote/ref upgrade contract and Ostrya API mapping.
- Rollback candidate ordering and fallback policy.
- Pinning and retention policy.
