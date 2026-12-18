# Commit and Composefs Image Resolution {#ostrya-bootup-commit-image-resolution}

## Ownership

**Ostrya** owns repository access, Commit/object resolution, object storage,
repository verification, and Composefs-related content access exposed by its
supported APIs.

**Ostrya-admin** coordinates administrative fetch/pull operations, Deployment
preparation, and next-boot activation.

**Ostrya-bootup** resolves already-available local content for the selected
Deployment. It does not implement a second repository parser, download upgrades,
or repair an incomplete repository during normal boot.

## Inputs and procedure

Inputs are the local repository context, selected Deployment identity, Commit
reference in deploy.toml, any defined image reference, and supported repository
format/version context.

Logical procedure:

1. Open the local repository using a supported Ostrya API.
2. Verify that it is readable in the boot environment.
3. Resolve the Commit reference and confirm its identity.
4. Resolve the Composefs image associated with that Commit.
5. Resolve all backing-content references required by the image.
6. Verify availability and apply the project's integrity policy.
7. Return a validated image reference/handle to root assembly.

This is a dependency sequence, not a claim about exact function names. The Rust
API must be checked against the pinned Ostrya version before implementation;
this architecture does not invent API symbols.

## Local-only baseline

Normal boot is deterministic and does not depend on network availability. The
selected Commit and all backing content must have been made available before
boot by installation or administrative operations.

Missing content is a repository/content failure. Bootup does not download a
replacement, select another Commit, or mutate Deployment metadata. Any future
network-assisted recovery mode requires a separate design.

## Identity and Composefs data model

Deployment ID identifies the managed bootable instance; Commit checksum
identifies immutable repository content. Several Deployments may reference one
Commit while retaining the owning State's shared `etc/` and `var/`, State
membership, durable outcome, and boot-resource associations.

Composefs combines an image metadata tree with backing data files stored in an
underlying filesystem. The image metadata alone is not all the content required
for mounting. Bootup must resolve both through Ostrya's supported integration
and must not assume a checksum maps to a conventional path unless Ostrya
explicitly defines that mapping.

The upstream Composefs project describes OverlayFS, EROFS, and optional
fs-verity use, and explains the separation of image metadata and backing data.
Those facts do not define Ostrya's repository layout or integrity policy.

Reference: [Composefs upstream
README](https://github.com/composefs/composefs/blob/main/README.md).

## Integrity and failures

Distinguish image metadata identity, backing-content identity, optional
fs-verity digests, Commit identity, and any signature/authenticity metadata. A
successful lookup alone does not prove all backing data is readable or that
configured integrity checks passed.

Fail if the repository cannot be opened, Commit/image is missing or invalid,
backing data is unavailable, integrity verification fails, or an unsupported
format is encountered. Never weaken integrity requirements to force a mount.

## Open questions

Exact Ostrya 0.20.0 API and minimum supported version; Commit-to-image reference
contract; backing-data API; integrity/trust profile; runtime helper or namespace
requirements; and stable error mapping.
