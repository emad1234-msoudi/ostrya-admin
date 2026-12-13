# libostree Reference Model {#ostree-reference-model}

## Purpose

libostree is a behavioral and implementation reference for mature system
administration. Ostrya may adopt useful administrative guarantees without
copying OSTree's repository format, checkout model, paths, or APIs.

Documentation must distinguish adopted behavior from deliberate Ostrya
differences and from mechanisms that do not apply.

## Sysroot and locking

libostree's `OstreeSysroot` provides a Sysroot-scoped management abstraction.
Its source warns that the object is not safe for concurrent use by threads
or external processes without external locking. Ostrya-admin should provide
cross-process coordination and a Sysroot-scoped context, while using its
own agreed `ostrya/repo/` layout.

Reference:
[ostree-sysroot.c](https://github.com/ostreedev/ostree/blob/main/src/libostree/ostree-sysroot.c).

## Stateroot and State

OSTree groups deployments under a stateroot and provides one shared
`/var` for that stateroot. Ostrya adopts the State concept and one
independent `var/` per State, but does not require OSTree's literal paths.

Reference:
[OSTree deployment documentation](https://github.com/ostreedev/ostree/blob/main/docs/deployment.md).

## Deployment identity and booted state

OSTree distinguishes the currently booted deployment from the deployment
selected as default for a subsequent boot. Ostrya must preserve this
distinction. Its Deployment ID is independent of the Commit checksum, and
booted identity is runtime evidence rather than a mutable field in
`deploy.toml`.

References:
[ostree-admin-status](https://ostreedev.github.io/ostree/man/ostree-admin-status.html)
and [ostree-admin-deploy](https://ostreedev.github.io/ostree/man/ostree-admin-deploy.html).

## Deploy, upgrade, and rollback

OSTree prepares a deployment for a later boot rather than replacing the
running tree in place. Ostrya adopts the separation between preparation and
activation. Upgrade orchestration belongs to Ostrya-admin, while repository
transfer and object operations are delegated to Ostrya APIs. Rollback selects
a retained earlier Deployment for a subsequent reboot.

References:
[ostree-admin-deploy](https://ostreedev.github.io/ostree/man/ostree-admin-deploy.html),
[ostree-admin-upgrade](https://ostreedev.github.io/ostree/man/ostree-admin-upgrade.html),
and [deployment documentation](https://github.com/ostreedev/ostree/blob/main/docs/deployment.md).

## Pinning, retention, and GC

OSTree's deployment pinning and cleanup behavior are useful references.
Ostrya's GC must additionally account for Composefs image objects, UKIs,
PE Addons, BLS entries, and in-progress transactions. It must protect the
booted Deployment and all resources required to keep it bootable.

Reference:
[ostree-admin-cleanup](https://ostreedev.github.io/ostree/man/ostree-admin-cleanup.html).

## /etc handling

OSTree traditionally performs a three-way configuration merge when
deploying. Ostrya deliberately uses a per-Deployment `etc/` upper copied
from a source Deployment at creation time. This is not OSTree behavior.
The copy must preserve OverlayFS metadata and be crash-safe.

Reference:
[OSTree deployment documentation](https://github.com/ostreedev/ostree/blob/main/docs/deployment.md).

## prepare-root

OSTree prepare-root is a reference for early-boot root preparation and
switch-root. Ostrya does not have to reproduce OSTree's mount remapping:
its final root is Composefs-based and its Physical Storage mount topology is
specified independently.

Reference:
[ostree-prepare-root](https://ostreedev.github.io/ostree/man/ostree-prepare-root.html).

## Feature mapping

| libostree concept | Ostrya treatment |
| ----------------- | ---------------- |
| Sysroot abstraction | Adopt concept; define Ostrya-specific layout |
| Cross-process locking | Adopt requirement; specify protocol |
| Stateroot | Adopt concept as State |
| One `/var` per stateroot | Adopt as one `var/` per State |
| Deployment identity | Adapt to independent Deployment ID |
| Deploy for next boot | Adopt; preparation and activation remain separate |
| Upgrade | Adopt workflow; Ostrya handles repository operations |
| Rollback | Select retained Deployment for reboot |
| Pinning and retention | Adapt into Ostrya GC reference graph |
| Three-way `/etc` merge | Do not adopt |
| OSTree checkout/hardlink tree | Do not adopt as runtime root |
| OSTree repository paths | Do not adopt |
| prepare-root mount remapping | Reference only |
| Bootloader installation | Out of scope |

## Version and evidence policy

The current Ostrya API research baseline is version 0.20.0 at commit
`43fe5f7960e47e66d665738fbd5e8c69dc701d0e`. API claims must be checked
against this revision unless a newer baseline is explicitly adopted.

Upstream `main` links are useful entry points but are mutable. Final
implementation decisions should cite versioned manuals or commit-pinned
source. libostree behavior must likewise be checked against the version
used during implementation.

## Open items

- Full libostree admin capability inventory.
- Ostrya API mapping for remote, pull, commit resolution, verification,
  Composefs image access, and GC.
- Exact lock and transaction semantics.
- Pinning/retention behavior and public API.
- Boot-entry selection integration and recovery.
