# libostree Feature Parity and Adaptation Matrix {#feature-parity}

## Purpose and interpretation

libostree is a behavioral reference, not an implementation dependency or a
requirement to reproduce its storage internals. This matrix records the
treatment of relevant capabilities in Ostrya-admin and Ostrya-bootup.

The source baseline for detailed API comparison must be pinned to a release or
commit before implementation. Upstream main links are mutable and are research
entry points, not a compatibility promise.

## Feature mapping

Table: libostree concept mapping {#parity-matrix}

| Capability                     | libostree reference                            | Ostrya treatment                                                                 | Status        |
| ------------------------------ | ---------------------------------------------- | -------------------------------------------------------------------------------- | ------------- |
| Sysroot context                | OstreeSysroot accessor and lifecycle API       | Adopt concept; one Sysroot per Admin instance; Composefs-specific layout         | Adapt         |
| Sysroot initialization         | ensure/initialize APIs                         | Explicit initialization; opening does not silently initialize                    | Adapt         |
| Online/offline management      | Sysroot APIs and mount-namespace support       | Adopt both contexts; define Composefs-native runtime evidence                    | Partial       |
| Cross-process locking          | ostree_sysroot_lock() and concurrency warning  | Adopt requirement; lock primitive and hierarchy TBD                              | Adapt         |
| State/stateroot                | Deployment guide describes stateroot           | Adapt as State with independent identity and State-owned var                     | Adapt         |
| Shared /var                    | One var per stateroot                          | Adopt one independent var per State                                              | Adopt         |
| Deployment identity            | Commit checksum plus deployment serial/path    | Independent Deployment ID; several Deployments may share one Commit              | Replace       |
| Deployment filesystem          | OSTree checkout/hardlink deployment            | Composefs image root; no checkout assumption                                     | Exclude       |
| Deployment preparation         | deploy_tree and deployment-writing workflow    | Prepare and publish; do not activate implicitly                                  | Adapt         |
| Upgrade                        | OstreeSysrootUpgrader and admin upgrade        | Admin orchestrates; Ostrya owns repository transfer                              | Adapt         |
| Origin/ref policy              | OSTree origin and refspec model                | Update-source schema and ownership remain open                                   | Open          |
| /etc configuration persistence | OSTree three-way merge behavior                | Share one State-owned OverlayFS upper across its Deployments                     | Adapt         |
| Booted deployment detection    | Sysroot booted state and deployment metadata   | Composefs-native runtime evidence and Bootup handoff                             | Adapt         |
| Next-boot selection            | Deployment ordering and bootloader integration | Separate activation contract; BLS alone is not a universal default API           | Adapt         |
| Rollback                       | Select older retained deployment               | Select retained Deployment for subsequent reboot                                 | Adopt concept |
| Pinning                        | deployment_set_pinned()                        | Explicit pin/retention roots in Admin reference graph                            | Adapt         |
| Cleanup                        | ostree_sysroot_cleanup() and repository prune  | Admin collects system graph; Ostrya collects repository graph                    | Adapt         |
| Kernel/initramfs               | OSTree boot checksum and entry generation      | Separate UKI and PE Addon artifact layers                                        | Replace       |
| BLS entries                    | OSTree bootloader integration                  | Admin owns project Type #1 entries, not Boot Manager installation/private config | Adapt         |
| Boot-time root setup           | ostree-prepare-root                            | Separate Ostrya-bootup assembles Composefs root                                  | Replace       |
| Recovery                       | Sysroot transaction and boot metadata behavior | Explicit cross-resource journal/recovery contract                                | Extend        |

## Verified upstream observations

The upstream deployment guide describes Deployments grouped by stateroot and one
shared `/var` per stateroot. OSTree's `/etc` migration/merge behavior is not
adopted. Ostrya extends State ownership to one shared `/etc` upper across that
State's Deployments; this is an Ostrya-specific design. Ostrya also does not
adopt OSTree's checkout layout.

The libostree Sysroot source warns that an OstreeSysroot object is not
automatically safe against concurrent threads or external processes and points
callers to an explicit lock API. This supports the need for cross-process
coordination; it does not select Ostrya's lock primitive.

The public API reference exposes deployment pinning, cleanup, and deployment
writing operations. The existence of a matching upstream API does not prove that
Ostrya should expose an identical Rust API or use the same persistence
mechanism.

## Ostrya-specific differences

The following are architectural constraints, not missing parity:

- Composefs is the final root representation.
- Ostrya, not Admin, owns repository object and Commit semantics.
- Deployment identity is independent of Commit identity.
- A State owns one independent var shared only within that State.
- Each State has one persistent etc upper shared by its Deployments; no
  per-Deployment copy occurs.
- Conventional Kernel and Initramfs are independently identified artifacts.
- Ostrya-bootup owns boot-time resolution and root assembly.
- The external Boot Manager remains outside the Admin/Bootup ownership boundary.

## Required next research

Before the Rust API is frozen, pin the libostree release/commit used for each
comparison and inspect source and tests for Sysroot lifecycle, lock behavior,
Deployment publication, staged Deployment semantics, booted Deployment
detection, pinning, cleanup, and recovery. Also pin the exact Ostrya dependency
revision and review the public API surface used by Admin.

## Primary references

- [libostree API
  reference](https://ostreedev.github.io/ostree/reference/reference.html)
- [OstreeSysroot
  implementation](https://github.com/ostreedev/ostree/blob/main/src/libostree/ostree-sysroot.c)
- [OSTree deployment
  guide](https://github.com/ostreedev/ostree/blob/main/docs/deployment.md)
- [OSTree deployment
  API](https://ostreedev.github.io/ostree/reference/ostree-Root-partition-mount-point.html)
- [Ostrya 0.20.0 reference
  commit](https://github.com/growler/ostrya/commit/43fe5f7960e47e66d665738fbd5e8c69dc701d0e)
