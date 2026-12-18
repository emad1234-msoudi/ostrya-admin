# Architecture and Implementation Acceptance Criteria {#acceptance-criteria}

## Purpose and maturity

This document defines acceptance criteria for future implementation and
integration validation. It does not report completed tests. Passing a criterion
requires a recorded test result against a named source revision and platform.

## Architecture conformance

Table: Architecture acceptance criteria {#architecture-acceptance}

| ID           | Criterion                                                                      | Evidence required                      |
| ------------ | ------------------------------------------------------------------------------ | -------------------------------------- |
| ACC-ARCH-001 | Admin, Bootup, Ostrya, and external Boot Manager boundaries are respected      | API/module review and dependency graph |
| ACC-ARCH-002 | One Admin instance cannot silently manage multiple Sysroots                    | API and state-isolation tests          |
| ACC-ARCH-003 | Offline and online management preserve the same persistent invariants          | Integration tests in both contexts     |
| ACC-ARCH-004 | No Admin/Bootup code installs or modifies Boot Manager binaries/private config | Code and packaging audit               |
| ACC-ARCH-005 | Repository internals are accessed only through supported Ostrya APIs           | Dependency/API audit                   |

## Storage and metadata

| ID          | Criterion                                                                   | Evidence required                     |
| ----------- | --------------------------------------------------------------------------- | ------------------------------------- |
| ACC-STO-001 | Physical Storage follows the ratified path and mount contract               | Layout conformance tests              |
| ACC-STO-002 | ext4 and Btrfs satisfy required publication and durability operations       | Filesystem matrix                     |
| ACC-STO-003 | State etc and var are independent across States and shared within one State | Mount and isolation tests             |
| ACC-STO-004 | Deployment IDs are unique and independent from Commit checksums             | Identity/property tests               |
| ACC-STO-005 | deploy.toml rejects invalid, unsupported, ambiguous, or mismatched metadata | Parser fuzzing and negative tests     |
| ACC-STO-006 | State etc upper mounts with supported OverlayFS semantics and metadata      | Kernel integration tests              |
| ACC-STO-007 | State .etc-work and etc upper are on the same filesystem                    | Runtime mount precondition test       |
| ACC-STO-008 | Concurrent overlays cannot use the same State workdir                       | Cross-process contention tests        |
| ACC-STO-009 | Persistent FHS paths follow the Ostrya mapping; /tmp uses /sysroot/tmp      | Image, mount topology, and boot tests |

## Lifecycle and transaction safety

| ID          | Criterion                                                                     | Evidence required            |
| ----------- | ----------------------------------------------------------------------------- | ---------------------------- |
| ACC-LIF-001 | Deployment preparation never changes next-boot selection implicitly           | Before/after selection tests |
| ACC-LIF-002 | Activation is explicit and requires referenced resources to be durable        | Activation integration tests |
| ACC-LIF-003 | Rollback selects a retained Deployment for a subsequent reboot                | Reboot test                  |
| ACC-LIF-004 | Booted identity is runtime-derived; durable outcomes live in deployments.toml | Online identity tests        |
| ACC-LIF-005 | GC preserves active, selected, pinned, retained, and recoverable references   | GC graph and race tests      |
| ACC-LIF-006 | Shared Commit/image/artifact references survive removal of one consumer       | Shared-reference tests       |
| ACC-LIF-007 | Locking works across threads, processes, and Sysroot aliases                  | Contention and alias tests   |
| ACC-LIF-008 | Recovery reconciles every documented transaction crash point                  | Crash-injection suite        |
| ACC-LIF-009 | GC is idempotent and has a non-mutating plan/dry-run mode                     | Repeat and dry-run tests     |

## Boot and standards conformance

| ID           | Criterion                                                                                       | Evidence required                      |
| ------------ | ----------------------------------------------------------------------------------------------- | -------------------------------------- |
| ACC-BOOT-001 | Bootup resolves exactly one Deployment selector                                                 | Kernel command-line parser tests       |
| ACC-BOOT-002 | Bootup validates State/Deployment/Commit/image relationships                                    | Negative metadata and repository tests |
| ACC-BOOT-003 | Composefs root mounts with expected backing store and integrity policy                          | Mount integration tests                |
| ACC-BOOT-004 | /etc OverlayFS mounts with valid upper/work topology                                            | Kernel integration tests               |
| ACC-BOOT-005 | BLS Type #1 profile conforms to UAPI.1, including conventional linux and initrd paths           | Independent parser/conformance tests   |
| ACC-BOOT-006 | Deferred UKI/PE Addon proposal is not a current baseline acceptance criterion                   | Not applicable until reconsidered      |
| ACC-BOOT-007 | Boot Manager loads the conventional kernel/initramfs and passes the effective command line      | Real firmware/VM integration test      |
| ACC-BOOT-008 | Authentication of separate kernel and initramfs is demonstrated under the approved trust policy | Secure Boot test matrix                |
| ACC-BOOT-009 | Boot success is reported only after final root transition                                       | Boot instrumentation test              |
| ACC-BOOT-010 | No automatic fallback occurs when selected Deployment is invalid                                | Negative boot test                     |

## Release gate

An implementation release must not claim full architecture conformance while any
mandatory criterion is untested. Open decisions affecting storage ABI, boot
interoperability, security, or data-loss safety are release blockers. A
criterion may be deferred only with an explicit owner-approved scope change and
documented impact.

Each release report must attach test output, source commit, environment
versions, and unresolved failures. This document is not a test report.
