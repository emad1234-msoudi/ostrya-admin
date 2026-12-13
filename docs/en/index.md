---
title: Ostrya System Management Architecture
subtitle: Core architecture, administrative subsystem, and bootup design
author: Ostrya Project
version: 0.5.0-draft
lang: en-US
date: 2026-12-13
---

# Ostrya System Management Architecture

This document set defines the intended architecture of the system-management
layer built around the Ostrya repository library and a Composefs-based
operating-system root.

It is a living Architecture Design Specification. Package 5 adds traceability,
parity analysis, scenarios, acceptance criteria, and an explicit register of
unresolved decisions. It does not claim implementation validation.

:::include
# [Architecture Overview](architecture/overview.md)
# [Project Scope and Goals](architecture/scope.md)
# [System Components and Responsibility Boundaries](architecture/system-boundaries.md)
# [Architecture Principles](architecture/principles.md)
# [Terminology and Status Model](architecture/terminology.md)
# [System Model](architecture/system-model.md)
# [Physical Storage and Sysroot](architecture/physical-storage.md)
# [State and Deployment Model](architecture/state-and-deployment-model.md)
# [Boot Architecture](architecture/boot-architecture.md)
# [Boot Flow and Root Assembly](architecture/boot-flow.md)
# [Security Architecture](architecture/security-model.md)
# [Reliability and Recovery Principles](architecture/reliability-and-recovery.md)
# [libostree Reference Model](architecture/ostree-reference-model.md)
# [Ostrya-admin Library Model](architecture/admin-library-model.md)
## [Sysroot Context and Lifecycle](architecture/sysroot-lifecycle.md)
## [Architecture-Level Locking and Transactions](architecture/locking-and-transactions.md)
## [Administrative Operations and Deployment Lifecycle](architecture/admin-operations.md)
## [System Garbage Collection and Resource Protection](architecture/garbage-collection.md)
## [Runtime Status and Booted Deployment Detection](architecture/runtime-status.md)
# [Ostrya-admin Architecture](ostrya-admin/overview.md)
## [Sysroot Management](ostrya-admin/sysroot-management.md)
## [State Management](ostrya-admin/state-management.md)
## [Deployment Management](ostrya-admin/deployment-management.md)
## [Upgrade Management](ostrya-admin/upgrade-management.md)
## [Activation and Rollback](ostrya-admin/activation-and-rollback.md)
## [Runtime Management](ostrya-admin/runtime-management.md)
## [Locking and Transactions](ostrya-admin/locking-and-transactions.md)
## [Boot Entry Management](ostrya-admin/boot-entry-management.md)
## [Boot Artifact Management](ostrya-admin/boot-artifact-management.md)
## [Garbage Collection](ostrya-admin/garbage-collection.md)
## [Administrative Recovery](ostrya-admin/recovery.md)
## [Public API Architecture](ostrya-admin/public-api.md)
# [Ostrya-bootup Architecture](ostrya-bootup/overview.md)
## [Ostrya-bootup Boot Flow](ostrya-bootup/boot-flow.md)
## [Physical Storage Discovery](ostrya-bootup/storage-discovery.md)
## [Deployment and State Resolution](ostrya-bootup/deployment-resolution.md)
## [Commit and Composefs Image Resolution](ostrya-bootup/commit-and-image-resolution.md)
## [Composefs Root Assembly](ostrya-bootup/composefs-root-assembly.md)
## [etc and var Preparation](ostrya-bootup/etc-and-var.md)
## [Final Root Transition](ostrya-bootup/switch-root.md)
## [Boot Result, Success Boundary, and Errors](ostrya-bootup/boot-result-and-errors.md)
# [Cross-Component Specifications](specifications/storage-layout.md)
## [Deployment Metadata Format](specifications/deploy-toml.md)
## [State and Deployment Identity](specifications/deployment-identity.md)
## [Boot Artifact Format](specifications/boot-artifact-format.md)
## [BLS Type #1 Entry Format](specifications/bls-entry-format.md)
## [Admin/Bootup Contract](specifications/admin-bootup-contract.md)
## [GC Reference Model](specifications/gc-reference-model.md)
## [Sysroot Lock Protocol](specifications/lock-protocol.md)
# [External References](references/libostree.md)
## [Ostrya Repository Library](references/ostrya-library.md)
## [UAPI Linux File System Hierarchy](references/uapi-filesystem-hierarchy.md)
## [UAPI Boot Loader Specification](references/uapi-boot-loader-specification.md)
## [UAPI Unified Kernel Image](references/uapi-uki.md)
## [Composefs](references/composefs.md)
## [Linux OverlayFS](references/overlayfs.md)
## [Linux Early Boot and Root Transition](references/linux-boot-process.md)
## [Visor Boot Manager](references/visor.md)
# [Architecture Decision Records](decisions/index.md)
## [ADR-001: Physical Storage Model](decisions/adr-001-physical-storage-model.md)
## [ADR-002: State and var Model](decisions/adr-002-state-and-var-model.md)
## [ADR-003: Deployment Identity](decisions/adr-003-deployment-identity.md)
## [ADR-004: Boot Artifact Architecture](decisions/adr-004-boot-artifact-architecture.md)
## [ADR-005: External Bootloader Independence](decisions/adr-005-bootloader-independence.md)
## [ADR-006: Deployment etc Management](decisions/adr-006-etc-management.md)
# [Validation and ADS Finalization](validation/requirements-matrix.md)
## [libostree Feature Parity](validation/feature-parity-matrix.md)
## [Boot and Lifecycle Scenarios](validation/boot-scenarios.md)
## [Failure Injection and Recovery Scenarios](validation/failure-scenarios.md)
## [Acceptance Criteria](validation/acceptance-criteria.md)
## [Open Questions and Decision Register](validation/open-questions.md)
:::
