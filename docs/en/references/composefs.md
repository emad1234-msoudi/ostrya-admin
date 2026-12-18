# Composefs Reference {#composefs-reference}

## Review record

- **Last reviewed:** 2026-12-18.
- **Version/revision:** Composefs source snapshot
  `ec2573a0f68f548ae91f3e10acc990a08f9122dc` (2026-07-28), with the [pinned
  upstream
  README](https://github.com/composefs/composefs/blob/ec2573a0f68f548ae91f3e10acc990a08f9122dc/README.md).
  Ostrya integration claims are tied to Ostrya 0.20.0, commit
  `43fe5f7960e47e66d665738fbd5e8c69dc701d0e`.
- **Exact source locations:** Composefs upstream README sections describing
  image/backing-store architecture and fs-verity; Ostrya
  `crates/ostrya/src/composefs.rs` and `crates/ostrya/src/image_commit.rs` at
  the pinned commit.
- **Claim boundary:** general Composefs behavior must be rechecked against a
  pinned upstream revision before implementation. Ostrya API observations are
  commit-specific; project storage and lifecycle rules remain project policy.

## Source and scope

Primary project source: [composefs upstream
README](https://github.com/composefs/composefs/blob/main/README.md). Ostrya
integration source: [Ostrya
0.20.0](https://github.com/growler/ostrya/tree/43fe5f7960e47e66d665738fbd5e8c69dc701d0e/crates/ostrya/src).

## Model

Composefs combines OverlayFS as the kernel interface, EROFS as the read-only
metadata image, and optionally fs-verity for backing-file integrity. The image
contains filesystem metadata; file data is stored in a backing store on a
conventional filesystem. Upstream describes ext4, XFS, and Btrfs as possible
backing filesystems.

Composefs does not itself provide persistent storage for backing data. The image
and backing store must remain available and mutually consistent.

## Integrity

Composefs can use fs-verity for backing file content and can verify the image
itself using an expected fs-verity digest. The exact integrity mode is a
mount/build policy and must be recorded by Ostrya's repository contract and the
Admin/Bootup handoff.

## Ostrya integration

At the owner-selected Ostrya 0.20.0 baseline, the Composefs module documents
image export, image commits, the COMPOSEFS_RELATION attachment, and
Repo::open_composefs_image. Bootup must use these supported APIs rather than
assume a fixed private repository path or parse image-commit internals.

## What remains project-specific

Composefs does not define Ostrya's State/Deployment metadata, boot selector,
mount namespace, Physical Storage layout, var attachment, /etc policy, or Admin
GC reference graph. Those remain defined by Ostrya specifications.
