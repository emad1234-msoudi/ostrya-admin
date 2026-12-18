# Ostrya Repository Library Reference {#ostrya-library-reference}

## Review record

- **Last reviewed:** 2026-12-14.
- **Version/revision:** Ostrya 0.20.0, commit
  `43fe5f7960e47e66d665738fbd5e8c69dc701d0e` (immutable baseline).
- **Exact source locations:** `crates/ostrya/src/image_commit.rs`
  (`Repo::open_composefs_image` and image-commit association);
  `crates/ostrya/src/composefs.rs` (Composefs image representation and
  repository integration); `crates/ostrya/src/prune.rs` (repository prune
  reachability and retention); `crates/ostrya/README.md` (crate/runtime
  overview).
- **Claim boundary:** source observations apply to this commit and the
  documented feature set; they are not a compatibility guarantee for later
  Ostrya releases.

## Reference baseline

The owner-selected baseline for initial Admin/Bootup integration research is
Ostrya 0.20.0 at commit
[43fe5f7960e47e66d665738fbd5e8c69dc701d0e](https://github.com/growler/ostrya/commit/43fe5f7960e47e66d665738fbd5e8c69dc701d0e).

This records facts inspected in that exact source revision. It is not a promise
that later releases preserve every API or behavior. Implementations must pin and
review the actual dependency version.

## Crate model and runtime

The crate README describes an asynchronous, pure-Rust library for reading and
writing OSTree-format repositories. Entry points include Repo::open and
Repo::create, transactions, commit/tree APIs, pull and local-pull operations,
verification, Composefs support, and maintenance modules.

The crate uses the smol runtime backend by default and exposes a tokio feature.
The README describes async I/O entry points, futures-io traits, optional Tokio
trait integration, cancellation by dropping the future, and synchronous
filesystem/syscall work grouped on the runtime's blocking pool.

Admin must choose and document a runtime compatibility strategy. It must not
assume Tokio is mandatory or silently create an incompatible runtime contract.

## Composefs image resolution

At the pinned revision, Repo::open_composefs_image resolves the image commit
associated with a tree Commit. The implementation documents lookup through the
COMPOSEFS_RELATION attachment first and a related-commit supplement in detached
metadata as the alternative lookup path. The result is optional when no image
commit is associated; malformed or inconsistent image references produce an
error rather than an implicit fallback.

The Composefs module documents the image commit's root image file as /root.cfs
and the repository object store as the backing content source. The exact image
representation and checks must be consumed through Ostrya's supported API, not
by duplicating internal parsing in Admin or Bootup.

Relevant pinned source:
- [image_commit.rs](https://github.com/growler/ostrya/blob/43fe5f7960e47e66d665738fbd5e8c69dc701d0e/crates/ostrya/src/image_commit.rs)
- [composefs.rs](https://github.com/growler/ostrya/blob/43fe5f7960e47e66d665738fbd5e8c69dc701d0e/crates/ostrya/src/composefs.rs)
- [Ostrya crate
  README](https://github.com/growler/ostrya/blob/43fe5f7960e47e66d665738fbd5e8c69dc701d0e/crates/ostrya/README.md)

## Repository pruning boundary

The pinned prune module defines repository-level reachability rooted in
repository refs and related Commit relationships, with configurable traversal
and retention behavior. It does not know Admin's State, Deployment, BLS,
Kernel/Initramfs artifact, or transaction references.

Admin must make required Commit/image references visible to Ostrya's supported
repository retention/prune mechanism before asking Ostrya to collect repository
content. The exact API and safe transaction ordering remain an implementation
blocker. Admin must not delete repository object paths itself.

Relevant pinned source:
[prune.rs](https://github.com/growler/ostrya/blob/43fe5f7960e47e66d665738fbd5e8c69dc701d0e/crates/ostrya/src/prune.rs).

## Integration implications

- Ostrya owns repository formats, object identity, repository transactions,
  Composefs image lookup, verification, and repository GC.
- Admin orchestrates higher-level upgrade and Deployment preparation.
- Bootup resolves the selected Commit and image at boot through supported APIs.
- Repository retention must be coordinated with Admin's independent reference
  graph.
- The linked version, enabled Cargo features, and runtime backend must be pinned
  before public Admin API design is finalized.

## Limitations

This reference does not define a stable Admin integration API, a persistent
Admin-to-Ostrya reference scheme, or a guarantee that every repository feature
is enabled in the eventual dependency build. Those require implementation-level
dependency and API review.
