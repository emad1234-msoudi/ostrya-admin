---
title: Ostrya System Management Architecture
subtitle: Architecture Design Specification
author: Ostrya Project
version: 0.3.0-draft
lang: en-US
date: 2026-12-13
---

# Ostrya System Management Architecture

This document set specifies the architecture of the system-management
components built around the Ostrya repository library and a Composefs-based
operating-system root.

It is a maintained Architecture Design Specification (ADS). It is developed
in reviewable packages and distinguishes accepted decisions, normative
project requirements, externally specified behavior, verified upstream
behavior, proposals, and open questions.

:::include
# [Core System Architecture](architecture/overview.md)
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
# [System Components and Responsibility Boundaries](architecture/system-boundaries.md)
# [System Model](architecture/system-model.md)
# [Physical Storage and Sysroot Model](architecture/physical-storage.md)
# [State and Deployment Model](architecture/state-and-deployment-model.md)
# [UEFI Boot and Boot Artifact Architecture](architecture/boot-architecture.md)
# [Security Architecture](architecture/security-model.md)
# [Reliability and Recovery Principles](architecture/reliability-and-recovery.md)
# [libostree Reference](references/libostree.md)
:::
