# Composefs Root Assembly {#ostrya-bootup-composefs-root-assembly}

## Purpose and inputs

Root assembly mounts the selected Deployment's Composefs image as the immutable
base of the final operating-system root and attaches the mutable State and
Deployment data required by that root. This is not an OSTree mutable checkout.

Inputs are a validated Deployment and State, resolved Commit/image, required
backing data, State `var/`, State `etc/` upper, State `.etc-work/`, and the
mount/integrity policies defined by later specifications.

## Composefs mount model

The upstream Composefs project combines Linux mechanisms including OverlayFS and
EROFS and can use fs-verity for backing-file verification. Image metadata and
backing data are distinct; backing files reside in an underlying filesystem.

Bootup resolves the image and backing data through Ostrya APIs, then uses the
Composefs mount interface or library integration selected by implementation.
This document does not prescribe a CLI invocation, Rust crate, mount option, or
backing-store path; verify these against pinned Composefs and Ostrya versions.

Reference: [Composefs upstream
README](https://github.com/composefs/composefs/blob/main/README.md).

## Assembly sequence

1. Prepare an isolated staging mountpoint for the final root.
2. Mount the selected Composefs image using resolved backing content.
3. Verify the mounted root and required image identity.
4. Confirm required paths, including the selected init executable.
5. Attach State var at the path defined by the filesystem-layout contract.
6. Mount the State etc overlay: image `/usr/etc` as lower, State `etc/` as
   upper, and State `.etc-work/` as workdir.
7. Prepare required runtime and kernel API mounts.
8. Preserve Physical Storage for runtime /sysroot.
9. Validate the complete mount graph before root transition.

Independent operations may be reordered, but dependencies and failure checks
must remain explicit.

## Mutable boundaries and mount visibility

Composefs supplies the immutable OS base. The State-scoped `/etc` overlay
supplies mutable configuration shared by Deployments in that State. The same
State's `var/` supplies persistent variable data shared among those Deployments.

Exact read-only status, mount flags, and other writable paths belong to
storage/security specifications. All mounts required by the final system must be
visible in the mount namespace that survives root transition. The namespace,
propagation, bind/move-mount, and cleanup strategy remains to be specified.

## Validation and failure

Before transition, validate successful Composefs mount and image identity,
availability/integrity of backing content, usable final init, State var
attachment, correct image-lower/State-upper/workdir relationship, required
runtime mounts, and Physical Storage runtime visibility.

Any mount or validation failure prevents transition. Report the failed phase and
underlying cause. Cleanup partial mounts safely; never delete persistent State
or repository data.

## Open questions

Composefs mount API/version; image identity verification; mount flags and
read-only policy; var path mapping; mount namespace/propagation; runtime
/sysroot graph; and image-integrity profile.
