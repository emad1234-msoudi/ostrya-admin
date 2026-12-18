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

The current raw-artifact baseline does not provide a unified PE-signature envelope for the Kernel and Initramfs. Authenticating one artifact does not automatically authenticate the other. The design must establish how each artifact is authenticated before execution, how expected integrity metadata is anchored in a trusted source, and how the BLS Type #1 entry and its `options` are protected and bound to the selected Deployment. Structural validation and content digests alone do not prove authenticity. Repository and Composefs image verification, and rollback/downgrade policy, are separate trust concerns.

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
- Secure Boot trust configuration, key lifecycle, and revocation where applicable.
- BLS entry and command-line integrity.
- BLS entry and command-line integrity.
- Deployment-to-artifact binding.
- Repository and image verification requirements.
- Downgrade, rollback, and recovery policy.
- Authorization and privilege boundaries for library callers.
- Protection against symlink, path traversal, and TOCTOU attacks.
