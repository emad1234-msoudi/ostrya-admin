# Deployment Management {#deployment-management}

## Purpose

A Deployment is an independently identified, prepared operating-system instance
belonging to one State and referencing an Ostrya Commit. It is the unit selected
by the boot chain and resolved by Ostrya-bootup for a particular boot.

A Commit and a Deployment are distinct identities. Multiple Deployments may
reference the same Commit. Deployment-specific metadata, boot-artifact
association, retention, and lifecycle are independent even when the immutable
repository content is identical. Mutable `etc/` and `var/` data belong to the
owning State.

## Deployment invariants

- Every Deployment belongs to exactly one State.
- Every Deployment has a unique Deployment ID within the defined identity scope.
- Every Deployment references a valid Commit in the installation's Ostrya
  repository.
- Multiple Deployments may reference one Commit.
- No Deployment owns a private `etc/` upper; its State owns the shared upper.
- Each Deployment has a `deploy.toml` metadata file.
- The currently booted status is runtime state and is not stored as a mutable
  truth in `deploy.toml`.
- A Deployment is not eligible for next-boot selection until all required
  resources are complete and validated.
- A Deployment can be prepared and retained without being selected for the next
  boot.

## Identity and metadata

The Deployment ID is the primary identity of a Deployment. The Commit checksum
is a content reference, not a unique Deployment identifier.

The agreed metadata filename is `deploy.toml`. Its conceptual information
includes:

- schema/version information;
- Deployment ID;
- owning State identity;
- Commit checksum or repository reference;
- operating-system identity derived from the Commit, including relevant
  `os-release` information;
- kernel information needed by management and boot-artifact association;
- creation and lifecycle metadata justified by the final specification;
- references to the selected Kernel and Initramfs, where the boot-artifact
  contract requires them.

The final schema must not contain a mutable `booted = true` assertion. It may
contain stable descriptive information, but booted identity must be derived from
trusted runtime evidence.

The identifier encoding, directory naming, ordering fields, schema migration,
and integrity protection are not finalized in this package. See the later
`deploy.toml` and Deployment Identity specifications.

## Creation and preparation

Deployment creation is an Ostrya-admin operation and is distinct from
activation.

The conceptual creation workflow is:

1. Validate the target Sysroot and State.
2. Resolve and validate the target Commit in the Ostrya repository.
3. Allocate a new Deployment ID that cannot collide with an existing or
   in-progress Deployment.
4. Create a private staging area for the Deployment.
5. Write the Deployment metadata in an incomplete or staged form.
6. Reuse the owning State's existing `etc/` upper; do not copy or fork it.
7. Associate and validate the required boot artifacts.
8. Validate the Commit and the Composefs image relationship through Ostrya.
9. Publish the Deployment atomically according to the storage transaction
   contract.
10. Make it visible as a prepared Deployment, without implicitly selecting it
    for next boot.

The exact ordering of artifact creation and repository verification may be
refined, but the invariant is fixed: an incomplete Deployment must never become
selectable for boot.

## State-owned /etc

The owning State has one persistent `etc/` upper shared by all its Deployments.
The selected image supplies `/usr/etc` as the lower layer, and the State's
`.etc-work/` is the OverlayFS workdir. Deployment creation does not copy
configuration from a source Deployment. A Deployment switch changes the image
lower but preserves the same State upper. Rollback therefore restores
Root/Commit only; it does not restore an older `/etc` configuration.

OverlayFS upper/work metadata requirements remain important, but there is no
per-Deployment upper-copy algorithm in the current baseline.

## Inspection and status

The State's `deployments.toml` is the architectural location for Deployment
membership and durable outcomes:

- **Prepared:** complete and available, but not yet successfully booted.
- **Booted successfully:** has crossed the Bootup success boundary at least
  once; this is historical, not current runtime identity.
- **Incomplete:** an identifiable boot attempt did not reach the success
  boundary.

The currently Booted Deployment is identified only through runtime evidence
under `/run/ostrya/`. The State registry must not be used as a current
`booted = true` flag. The exact registry schema, reader/validation semantics, writer, and Admin/Bootup
handoff remain open under OQ-035; this document does not prescribe which
component updates the durable outcome.

Selection for next boot, Retained, and Pinned are separate selection/protection
facts and may overlap with a durable boot outcome. They are not additional
mutually exclusive values of the durable outcome field. The per-Sysroot XBOOTLDR
`deployment.toml` is a boot-resource inventory, not this State registry.

## Deletion

Deleting a Deployment is an Ostrya-admin operation. It must be refused while the
Deployment is currently booted, selected for next boot without a safe
replacement transaction, pinned, retained by policy, referenced by an
in-progress transaction, or required for recovery.

A successful deletion must coordinate:

- the Deployment metadata and State registry association;
- its BLS entry;
- its references to Kernel and Initramfs artifacts;
- its reference to the Commit and associated Composefs image;
- any other resources introduced by later specifications.

The shared Commit, Composefs image, Kernel Artifact or Initramfs Artifact must
remain while another protected Deployment requires it. Deletion of the
Deployment record is not permission to directly unlink shared repository
objects.

## Ordering

The library must expose a deterministic way to enumerate Deployments and
distinguish the booted, next-boot, retained, and other entries. The final
ordering policy must not assume that directory sort order is a safe boot
priority.

OSTree uses deployment ordering and distinguishes booted, pending, and rollback
Deployments. Ostrya adopts the lifecycle distinction, but its Deployment ID and
BLS selection model are independent. The final ordering and default-selection
contract is specified in [Activation and rollback](activation-and-rollback.md).

## libostree comparison

OSTree models a deployment as a particular commit deployed under a stateroot,
with additional serial identity and boot metadata. It supports retaining
selected prior deployments and distinguishes booted and pending deployments.

Ostrya adopts the distinction between a Commit and an installed Deployment, and
the need for stable Deployment lifecycle management. It intentionally permits
multiple Deployments per Commit and uses a Composefs image rather than an OSTree
checkout. Its State-shared `etc/` upper is not copied per Deployment and is not
three-way merged.

Primary references:
- [OSTree deployment
  documentation](https://github.com/ostreedev/ostree/blob/main/docs/deployment.md)
- [OstreeDeployment
  API](https://ostreedev.github.io/ostree/reference/ostree-ostree-deployment.html)

## Open questions

- What is the exact Deployment ID format and uniqueness scope?
- What directory name is derived from the Deployment ID?
- What metadata is required to represent prepared, incomplete, and retained
  states?
- Which ordering policy is exposed to callers independently of BLS priority?
