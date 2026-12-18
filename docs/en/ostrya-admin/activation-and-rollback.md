# Activation and Rollback {#activation-and-rollback}

## Purpose

Activation explicitly selects a prepared Deployment for a subsequent boot.
Rollback is the same operation applied to a previously retained Deployment.
Preparation never implicitly changes next-boot selection. Switching Deployments
requires reboot; Ostrya-admin does not replace the running Composefs root in
place.

## Facts that must remain distinct

The architecture uses three independent kinds of information:

- **Durable Deployment outcome:** stored in the owning State's
  `deployments.toml`. A Deployment is registered and ready but not yet
  successfully booted, has completed a successful boot, or has an incomplete
  outcome because a boot attempt failed or did not complete.
- **Current Booted identity:** runtime evidence published by Bootup under
  `/run/ostrya/` after successful root transition. It is not a persistent
  `booted = true` field.
- **Next-boot selection:** the Deployment the external Boot Manager integration
  is configured to select on a subsequent boot.

Retention and pinning are protection properties used by GC; they are not
additional mutually exclusive Deployment lifecycle states. This model does not
introduce a large internal state machine.

## Activation

Activation validates that the target Deployment is registered, complete, and
eligible for boot. It verifies its Commit/Composefs relationship, metadata,
conventional Kernel and Initramfs artifacts, BLS Type #1 entry data, and
required boot-resource publication. It then applies the supported next-boot
selection integration.

The previous valid selection must remain protected until the new selection is
safely established. A selected entry must never reference incomplete or
unpublished resources. Exact transaction mechanics remain implementation-defined
within the publication and recovery contracts.

## Boot Manager boundary

Ostrya-admin manages Ostrya-owned BLS Type #1 entries and boot artifacts. It
does not install, build, patch, replace, update, internally configure, or
maintain the external Boot Manager, and it does not manage firmware NVRAM
BootOrder.

BLS describes entries; it does not define one universal persistent-default or
one-time selection interface for every Boot Manager. Admin may report next-boot
selection only when it can establish that fact through a documented integration
contract. The existence of a BLS entry alone is not proof that it is selected.

## Rollback

Rollback selects a retained earlier Deployment for a subsequent boot. It does
not reverse repository history, rewrite a Commit, or mutate the running root.
Bootup resolves the selected Deployment through the same procedure used for
ordinary activation.

Because `etc/` and `var/` belong to the State, rollback changes the immutable
Root/Commit and its `/usr/etc` lower layer but preserves the State's existing
configuration upper and persistent data. It does not restore an older
Deployment-specific `etc/`, because no such directory exists.

## Failure and cancellation

A failure before next-boot selection is published must leave the previous
selection intact. If interruption occurs during publication, recovery must
determine which selection is authoritative and preserve all resources required
by either possible boot path until reconciliation completes.

The API may permit cancellation during validation and staging. A critical
publication sequence must either complete or leave enough durable information
for safe recovery.

## libostree relationship

libostree distinguishes the currently Booted Deployment from the deployment
configured for a later boot and supports adding Deployments without making them
the default. Ostrya adopts these lifecycle distinctions while keeping
preparation and activation explicit and keeping Boot Manager internals outside
Admin's ownership.

Primary references:
- [OSTree deployment
  API](https://ostreedev.github.io/ostree/reference/ostree-Root-partition-mount-point.html)
- [ostree-admin-deploy](https://ostreedev.github.io/ostree/man/ostree-admin-deploy.html)
- [OSTree deployment
  model](https://github.com/ostreedev/ostree/blob/main/docs/deployment.md)

## Open questions

- Which documented Boot Manager integration provides persistent next-boot
  selection for the supported target?
- Is one-time boot selection required in the initial supported profile?
- Which component, if any, owns boot-attempt counting and automatic fallback?
- What is the exact policy for retaining the previously Booted Deployment after
  successful activation?
