# Security Architecture {#security-architecture}

## Security scope

This document establishes security concerns that cross component boundaries. It
does not claim a completed threat model or prescribe unverified cryptographic
mechanisms. Detailed controls belong in the relevant component and format
specifications.

The architecture must protect the integrity and availability of the selected
Deployment, its repository content, its Composefs image, its configuration
state, and the boot artifacts required to enter it.

## Trust boundaries

The principal trust boundaries include:

- UEFI firmware and Secure Boot policy;
- the external UEFI Boot Manager and its selection mechanism;
- BLS entry files and their options;
- conventional Kernel and Initramfs artifacts;
- initramfs and Ostrya-bootup;
- Physical Storage and the Ostrya repository;
- Deployment metadata and State-owned persistent data;
- online administrative callers and offline management environments.

The threat model must state which actors and storage modifications are
considered hostile, accidental, or out of scope.

## Boot artifact integrity

Secure Boot may authenticate EFI executables according to the platform's trust
configuration, but this must not be generalized into a claim that every BLS
entry, option, or referenced mutable file is authenticated by the same
mechanism.

The current baseline stores conventional Kernel and Initramfs artifacts
separately. The project does not claim that Secure Boot authenticates both
artifacts or the BLS entry and command line as one signed unit.
Repository/Commit verification and content digests can detect invalid or
corrupted content according to their respective trust models, but a digest
stored only in mutable metadata is not an authenticity guarantee.

The initial architecture should keep the trust model bounded: validate
repository objects and Composefs image references through Ostrya's supported
verification facilities; validate artifact type, identity, architecture, and
recorded digest before publication/use; and make no blanket Secure Boot or
complete boot-chain authenticity claim. Whether additional pre-execution
authentication is required for the separate initramfs remains an explicit
security question, not a reason to introduce UKI into the current baseline.

The exact security guarantees depend on the chosen UEFI, bootloader, stub,
signing, and storage configuration and must be documented with version-specific
evidence.

## Administrative safety

Ostrya-admin must prevent accidental destructive operations against the booted
Deployment and resources needed by the running system. Locking, authorization,
reference accounting, transaction recovery, and GC safety are security-relevant
controls as well as reliability requirements.

Online management must not assume that a caller can safely mutate every path
merely because it has filesystem access. Operations affecting the booted root,
State data, or active boot path require explicit constraints.

## Metadata and repository trust

Deployment metadata must be validated before use. Its schema version,
identifiers, Commit references, and artifact associations must be checked.
Metadata stored beside an object is not automatically a cryptographic trust
anchor for that object.

The final design must define the integrity relationship between repository
verification, Commit references, Composefs image references, Deployment
metadata, and boot artifacts.

## Open security work

- Threat model and attacker capabilities.
- Pre-execution authentication of the separate Kernel and Initramfs artifacts.
- Whether separate Initramfs pre-execution authentication is required and how it
  can be provided without expanding the current boot architecture.
- BLS entry and command-line integrity assumptions for each supported Boot
  Manager.
- Deployment-to-artifact binding and repository/image verification evidence.
- Downgrade and rollback authorization only if a concrete threat model requires
  it.
- Authorization and privilege boundaries for library callers.
- Protection against symlink, path traversal, and TOCTOU attacks.
