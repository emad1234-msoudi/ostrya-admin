# Boot and Lifecycle Scenarios {#boot-scenarios}

## Purpose

These scenarios define observable behavior to be tested for Ostrya-admin and
Ostrya-bootup. They are test specifications, not evidence that the scenarios
have passed.

## Scenario catalogue

Table: Required boot and lifecycle scenarios {#boot-scenario-matrix}

| ID       | Scenario                                                         | Preconditions                                                            | Expected result                                                                                     |
| -------- | ---------------------------------------------------------------- | ------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------- |
| BOOT-001 | First boot of valid Deployment                                   | State, metadata, Commit/image, artifacts, BLS entry are valid            | Bootup resolves that Deployment, assembles Composefs root, attaches State data and transitions root |
| BOOT-002 | Boot older retained Deployment                                   | Older Deployment and boot artifacts remain protected                     | Older Deployment boots through the same path; no special rollback path in Bootup                    |
| BOOT-003 | Prepared but inactive Deployment exists                          | New Deployment complete but not activated                                | Existing next-boot selection remains unchanged                                                      |
| BOOT-004 | Explicit activation                                              | Prepared target and all referenced resources validate                    | New selection is published safely; reboot is required to switch                                     |
| BOOT-005 | Rollback activation                                              | Retained older Deployment is valid                                       | Older Deployment becomes next-boot target; current root remains unchanged until reboot              |
| BOOT-006 | Two Deployments share one Commit                                 | Distinct Deployment IDs reference same Commit                            | Both remain independently addressable; deleting one does not reclaim shared content                 |
| BOOT-007 | Two States have independent mutable data                         | Each State has one or more Deployments                                   | Each boot sees only its State etc and var; no cross-State sharing                                   |
| BOOT-008 | State has no Deployment                                          | Empty valid State                                                        | Admin can inspect it; Bootup cannot select it as bootable                                           |
| BOOT-009 | Offline Admin opens unbooted Sysroot                             | Target is not current root                                               | Admin validates and manages without relying on runtime-only /run metadata                           |
| BOOT-010 | Online Admin inspects current Sysroot                            | Runtime boot identity evidence is available                              | Booted Deployment is reported from runtime evidence, not mutable metadata                           |
| BOOT-011 | Composefs image resolution returns no image                      | Commit has no supported image association                                | Boot fails explicitly; no fallback to another Commit or Deployment                                  |
| BOOT-012 | Deployment metadata points to mismatched State                   | Ownership relation is inconsistent                                       | Bootup rejects metadata before attaching State data                                                 |
| BOOT-013 | BLS entry references conventional Kernel and Initramfs artifacts | Conventional linux/initrd profile supported by the selected Boot Manager | Kernel and initramfs load and effective cmdline matches contract                                    |
| BOOT-014 | Conventional BLS profile unsupported by Boot Manager             | Loader lacks required linux/initrd behavior                              | Compatibility test fails; platform is not declared supported                                        |
| BOOT-015 | Boot success handoff                                             | Root assembly and root transition complete                               | Bootup reports success at defined boundary; later service health is separate                        |
| BOOT-016 | User-space service fails after root transition                   | Bootup already completed successfully                                    | This does not retroactively change Bootup success                                                   |
| BOOT-017 | Two Ostrya installations share one disk's XBOOTLDR               | Distinct Sysroot UUIDs and Physical Storage roots                        | Both entries/namespaces coexist; one Sysroot cannot mutate the other's resources                    |
| BOOT-018 | XBOOTLDR detached during offline preparation                     | Physical Storage boot/ exists but XBOOTLDR is not mounted                | Deployment/artifacts are staged locally; no files are written into the unmounted boot/ directory    |
| BOOT-019 | Attach XBOOTLDR after offline preparation                        | Staged transaction and expected BootStore identity exist                 | Artifacts copy/verify, inventory publishes, BLS publishes last                                      |
| BOOT-020 | Missing or mismatched mandatory XBOOTLDR                         | Bootup or Admin cannot validate assigned partition                       | Boot/publication fails closed; no ESP or underlying boot/ fallback                                  |
| BOOT-021 | Two Sysroots publish concurrently to one store                   | Both target same shared XBOOTLDR                                         | BootStore coordination serializes shared directory mutations                                        |
| BOOT-022 | Multi-disk BootStore copies disagree                             | Sysroot requires more than one bootable disk                             | GC uses union of references; unavailable/stale store prevents destructive collection                |
| BOOT-023 | Inventory and BLS disagree                                       | Inventory references entry missing or with mismatched content            | Report inconsistency; retain referenced artifacts and require recovery                              |

## Detailed execution notes

### BOOT-001: First valid boot

The fixture must include known State and Deployment IDs, metadata schema
version, Commit checksum, resolvable Composefs image, State State etc upper,
State var, State .etc-work, State registry, boot entry, conventional Kernel, and
Initramfs artifacts. Record kernel, initramfs, Boot Manager, filesystem, and
UEFI firmware versions.

Assertions cover identity resolution, path containment, image integrity, mount
ordering, OverlayFS same-filesystem requirements, final mount topology, and
root-transition result.

### BOOT-003: Preparation must not activate

Run Deployment preparation while a different Deployment is Default. Read
selection before and after. Selection must remain unchanged unless the caller
separately invokes activation. Include failure during each preparation phase.

### BOOT-006: Shared repository content

Create two distinct Deployment IDs pointing at one Commit. Remove one Deployment
under permitted policy. Verify the second Deployment and all repository
objects/image content it requires remain resolvable.

### BOOT-013 and BOOT-014: Boot Manager conformance

Test the exact BLS Type #1 entry with linux and initrd referencing the
conventional artifact formats. Do not infer support from a different BLS profile
or a different kernel/initramfs format. Capture the actual kernel command line
and verify the loaded kernel and initramfs identities. Visor remains unverified
until this test passes against a pinned revision.

## Scenario execution record

For each implementation run, record test ID and source revision; firmware,
hardware or VM configuration; kernel, initramfs, and Boot Manager versions;
filesystem and mount topology; fixture identities and hashes; expected and
actual observations; pass/fail result; and diagnostic logs.

No scenario in this document is claimed to have been executed.
