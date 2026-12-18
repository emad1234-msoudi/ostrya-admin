# libostree Reference {#libostree-reference}

## Review record

- **Last reviewed:** 2026-12-18.
- **Version/revision:** source snapshot
  `5e825f1304c727862642a518861d94306e6ab96d` (2026-12-11). [Pinned upstream
  source](https://github.com/ostreedev/ostree/tree/5e825f1304c727862642a518861d94306e6ab96d).
  The API manual still uses a rolling `latest` URL; source-level observations
  below are tied to this commit and must be rechecked against the chosen
  release.
- **Exact source locations:** `OstreeSysroot` API reference;
  `src/libostree/ostree-sysroot.c`; `docs/deployment.md`; the
  `ostree-admin-deploy`, `ostree-admin-upgrade`, `ostree-admin-status`,
  `ostree-admin-cleanup`, and `ostree-prepare-root` manuals;
  `src/switchroot/ostree-prepare-root.c`.
- **Claim boundary:** this is a behavioral research map, not a version-pinned
  feature-parity statement. No implementation-level API or behavior should be
  inferred until a target libostree revision is selected and inspected.

## Purpose and limits

libostree is a primary behavioral reference for mature immutable-operating
system administration concepts. Ostrya-admin may adopt useful lifecycle
semantics, safety properties, and API design lessons without copying OSTree's
repository format, checkout-based deployment model, on-disk paths, or
implementation details.

This document is a research map, not a claim of complete feature parity. Each
feature must be checked against the exact libostree version selected for
implementation research. Upstream `main` links are useful entry points but are
mutable; accepted design decisions should cite versioned manuals, API
documentation, or commit-pinned source.

## Sysroot abstraction and locking

The `OstreeSysroot` API represents an installation root and exposes operations
over its deployments and repository context. Its concurrency requirements and
lock behavior are important references for Ostrya-admin's Sysroot-scoped library
context.

Primary sources:
- [OstreeSysroot
  API](https://ostree.readthedocs.io/en/latest/ostree-OstreeSysroot/)
- [libostree Sysroot
  implementation](https://github.com/ostreedev/ostree/blob/5e825f1304c727862642a518861d94306e6ab96d/src/libostree/ostree-sysroot.c)

Ostrya-admin is intended to provide one Sysroot context per library instance.
Its exact threading model, cross-process lock protocol, and transaction behavior
are project-specific and require their own specification.

## Deployment and stateroot concepts

OSTree groups deployments under a stateroot and distinguishes a deployment from
the commit it checks out. This is a useful reference for Ostrya's State and
Deployment concepts.

Ostrya's confirmed model differs in important ways:

- one independent `var/` belongs to each State;
- each Deployment has an independent identity;
- multiple Deployments may reference the same Ostrya Commit;
- the runtime root is assembled from a Composefs image rather than an OSTree
  checkout tree;
- the State owns one shared `etc/` upper across all its Deployments; this is an
  Ostrya-specific extension, not libostree behavior.

Primary sources:
- [OSTree deployment
  documentation](https://github.com/ostreedev/ostree/blob/5e825f1304c727862642a518861d94306e6ab96d/docs/deployment.md)
- [OstreeSysroot
  API](https://ostree.readthedocs.io/en/latest/ostree-OstreeSysroot/)

## Deployment creation, upgrade, and activation

OSTree's administrative deployment and upgrade workflows are references for
preparing a new system version for a later boot, managing deployment ordering,
and separating the currently booted deployment from a deployment selected for a
subsequent boot.

Ostrya adopts the high-level lifecycle distinction that preparation does not
replace the running root and that switching Deployments requires a reboot.
Ostrya-admin obtains or resolves Commits through Ostrya APIs rather than
reimplementing repository transfer.

Primary sources:
- [ostree-admin-deploy](https://ostreedev.github.io/ostree/man/ostree-admin-deploy.html)
- [ostree-admin-upgrade](https://ostreedev.github.io/ostree/man/ostree-admin-upgrade.html)
- [OSTree deployment
  documentation](https://github.com/ostreedev/ostree/blob/5e825f1304c727862642a518861d94306e6ab96d/docs/deployment.md)

## Booted deployment and status

OSTree exposes information about the currently booted deployment and
distinguishes it from the deployment configured for a later boot. Ostrya
requires the same conceptual distinction, but its runtime identity protocol must
be designed for the Composefs root and the Ostrya-bootup handoff.

Primary source:
[ostree-admin-status](https://ostreedev.github.io/ostree/man/ostree-admin-status.html).

A mutable `booted = true` field in Deployment metadata is not authoritative
runtime evidence in the Ostrya design.

## Pinning, retention, and cleanup

OSTree's pinning and cleanup mechanisms are references for protecting
Deployments from ordinary cleanup. Ostrya's GC has additional reference classes:
Composefs image objects, conventional Kernel and Initramfs artifacts, BLS
entries, and resources held by in-progress transactions. The deferred UKI/PE
Addon proposal is not part of the current artifact baseline.

Primary source:
[ostree-admin-cleanup](https://ostreedev.github.io/ostree/man/ostree-admin-cleanup.html).

The exact Ostrya retention policy and public pinning API remain to be specified.
Feature parity must not be assumed from the existence of a similarly named
concept.

## /etc behavior

The pinned OSTree deployment documentation describes `/etc` migration/merge
behavior and one traditional `/var` per stateroot. Ostrya does not adopt the
three-way `/etc` merge. Instead, Ostrya assigns one persistent OverlayFS upper
to each State and shares it across that State's Deployments. The selected
image's `/usr/etc` supplies the lower layer. This is an Ostrya-specific design,
not libostree behavior.

OSTree's upstream [adapting existing distributions
guide](https://ostreedev.github.io/ostree/adapting-existing/) provides a
recommended FHS mapping: `/home` → `/var/home`, `/opt` → `/var/opt`, `/srv` →
`/var/srv`, `/root` → `/var/roothome`, `/usr/local` → `/var/usrlocal`, `/mnt` →
`/var/mnt`, and `/tmp` → `/sysroot/tmp`. The guide explicitly allows OSes to
omit paths they do not support; this is a recommended OS adaptation, not a
libostree-enforced ABI.

Ostrya adopts this complete mapping for its supported profile, with one
important State-isolation rule: `/var/home` is a real directory in the owning
State's `var/`, not a symlink to global `/sysroot/home`. The guide documents a
default double-indirection option that can make `/home` global across
Deployments; Ostrya deliberately does not use it because user data belongs to
the State. The upstream [OSTree and /var handling
guide](https://ostreedev.github.io/ostree/var/) also documents optional initial
`/var` content propagation from a Commit when the stateroot's `/var` is empty.
Ostrya's profile instead requires Commit `/var` to be empty and creates
State-local targets during boot.

Primary source: [OSTree deployment
documentation](https://github.com/ostreedev/ostree/blob/5e825f1304c727862642a518861d94306e6ab96d/docs/deployment.md).

## Early boot and root preparation

OSTree's prepare-root implementation and documentation are references for
early-boot deployment resolution, mount preparation, and root transition.

Ostrya-bootup uses a Composefs-native root assembly model and has its own
Physical Storage visibility requirements. It must not blindly copy OSTree mount
remapping or checkout assumptions.

Primary sources:
- [ostree-prepare-root
  manual](https://ostreedev.github.io/ostree/man/ostree-prepare-root.html)
- [ostree-prepare-root
  source](https://github.com/ostreedev/ostree/blob/5e825f1304c727862642a518861d94306e6ab96d/src/switchroot/ostree-prepare-root.c)

## Initial feature mapping

Table: Initial libostree-to-Ostrya concept mapping {#libostree-feature-mapping}

| libostree concept                     | Ostrya treatment                                                    |
| ------------------------------------- | ------------------------------------------------------------------- |
| Sysroot abstraction                   | Adopt concept; define Ostrya-specific context and layout            |
| Sysroot locking                       | Adopt safety requirement; define project lock protocol              |
| Stateroot                             | Adapt as State                                                      |
| Shared stateroot `/var`               | Adopt one independent `var/` per State                              |
| Deployment identity                   | Adapt to independent Deployment ID                                  |
| Commit and deployment distinction     | Adopt; multiple Deployments may reference one Commit                |
| Deploy for later boot                 | Adopt lifecycle concept; separate preparation and activation        |
| Upgrade workflow                      | Adapt; use Ostrya repository APIs                                   |
| Booted Deployment status              | Adopt conceptual distinction; define Composefs-native evidence      |
| Rollback                              | Select a retained Deployment for a subsequent reboot                |
| Pinning and retention                 | Research and adapt to Ostrya GC reference graph                     |
| Three-way `/etc` merge                | Do not adopt; share one State-owned upper across its Deployments    |
| OSTree checkout/hardlink runtime root | Do not adopt                                                        |
| OSTree repository layout              | Do not adopt                                                        |
| prepare-root                          | Behavioral reference only; implement Composefs-native root assembly |
| Bootloader installation               | Outside project scope                                               |

This mapping is preliminary. Each row must be backed by source-level research
and a decision in the relevant component or specification document before it is
treated as a complete feature-parity result.

## Research baseline

The owner identified Ostrya 0.20.0 at commit
[`43fe5f7960e47e66d665738fbd5e8c69dc701d0e`](https://github.com/growler/ostrya/commit/43fe5f7960e47e66d665738fbd5e8c69dc701d0e)
as the initial API research baseline. This is separate from the libostree
version baseline, which must be selected and recorded when detailed API mapping
begins.

## Research checklist

The detailed Admin package must investigate Sysroot initialization and reload,
online and offline management, lock acquisition and concurrency, Deployment
creation and ordering, staged or prepared Deployments, upgrade and repository
interaction, booted Deployment detection, next-boot selection, rollback,
pinning, retention, boot-entry lifecycle, transaction recovery, and GC/reference
safety.

This checklist identifies research topics; it does not require Ostrya to copy
every libostree feature.

## Separate Sysroot and boot filesystem descriptors

The pinned `ostree-sysroot.c` source maintains separate `sysroot_fd` and
`boot_fd` descriptors. This is a useful architectural precedent: the physical
root and its boot filesystem are distinct storage resources even when the
runtime mount graph makes one appear below the other.

The same pinned source's `validate_boot_fd()` currently rejects VFAT with the
error that `/boot cannot currently be a vfat filesystem`. This is an OSTree
implementation constraint, not a UAPI prohibition on VFAT XBOOTLDR. It is
associated with OSTree's own boot filesystem model and must not be generalized
to Ostrya. Ostrya's Composefs design uses ordinary BLS files and regular PE
artifacts on XBOOTLDR, with a separate per-Sysroot inventory and transaction
protocol. VFAT durability, synchronization, filename, and concurrency behavior
must still be tested directly.

The same source documents that an `OstreeSysroot` object is not inherently safe
for concurrent threads or external processes and exposes explicit Sysroot
locking. This supports Ostrya's requirement for cross-process coordination, but
does not require copying libostree's exact locking implementation.

Pinned evidence: [ostree-sysroot.c at
5e825f1304c727862642a518861d94306e6ab96d](https://github.com/ostreedev/ostree/blob/5e825f1304c727862642a518861d94306e6ab96d/src/libostree/ostree-sysroot.c).
