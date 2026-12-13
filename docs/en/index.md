---
title: Ostrya System Management Architecture
subtitle: Core architecture, administrative subsystem, and bootup design
author: Ostrya Project
version: 0.4.0-draft
lang: en-US
date: 2026-12-13
---

# Ostrya System Management Architecture

This document set defines the intended architecture of the system-management
layer built around the Ostrya repository library and a Composefs-based
operating-system root.

It is a living architecture specification. Each package adds a focused
architectural layer while preserving explicit links to upstream standards
and reference projects.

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
# [libostree Reference Model](architecture/ostree-reference-model.md)
# [Ostrya-admin Library Model](architecture/admin-library-model.md)
# [Sysroot Context and Lifecycle](architecture/sysroot-lifecycle.md)
# [Locking and Transactions](architecture/locking-and-transactions.md)
# [Administrative Operations and Deployment Lifecycle](architecture/admin-operations.md)
# [Garbage Collection and Resource Protection](architecture/garbage-collection.md)
# [Runtime Status and Booted Deployment Detection](architecture/runtime-status.md)
# [Ostrya-bootup Architecture](ostrya-bootup/overview.md)
## [Ostrya-bootup Boot Flow](ostrya-bootup/boot-flow.md)
## [Physical Storage Discovery](ostrya-bootup/storage-discovery.md)
## [Deployment and State Resolution](ostrya-bootup/deployment-resolution.md)
## [Commit and Composefs Image Resolution](ostrya-bootup/commit-and-image-resolution.md)
## [Composefs Root Assembly](ostrya-bootup/composefs-root-assembly.md)
## [etc and var Preparation](ostrya-bootup/etc-and-var.md)
## [Final Root Transition](ostrya-bootup/switch-root.md)
## [Boot Result, Success Boundary, and Errors](ostrya-bootup/boot-result-and-errors.md)
# [Specifications](specifications/storage-layout.md)
## [Deployment Metadata Format](specifications/deploy-toml.md)
## [State and Deployment Identity](specifications/deployment-identity.md)
## [Boot Artifact Format](specifications/boot-artifact-format.md)
## [BLS Type #1 Entry Format](specifications/bls-entry-format.md)
## [Admin/Bootup Contract](specifications/admin-bootup-contract.md)
## [GC Reference Model](specifications/gc-reference-model.md)
## [Sysroot Lock Protocol](specifications/lock-protocol.md)
:::
