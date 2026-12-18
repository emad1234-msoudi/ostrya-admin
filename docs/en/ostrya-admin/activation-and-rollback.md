# Activation and Rollback {#activation-and-rollback}

## Purpose

Activation is the explicit operation that selects a prepared Deployment for a
subsequent boot. Rollback is the same operation applied to a previously retained
Deployment.

Creating or preparing a Deployment must not implicitly activate it. This
separation is an owner-confirmed requirement.

Switching Deployments requires reboot. Ostrya-admin does not replace the running
Composefs root in place.

## Selection concepts

The library must distinguish:

- **Booted Deployment:** the Deployment currently backing the running system.
- **Next-boot Deployment:** the Deployment the boot configuration is intended to
  select on the next boot.
- **Prepared Deployment:** a complete Deployment that is available but not
  selected for the next boot.
- **Retained Deployment:** a Deployment preserved for rollback or policy
  reasons.
- **Pinned Deployment:** a Deployment explicitly protected from ordinary garbage
  collection.

These concepts may overlap where appropriate. For example, a next-boot
Deployment may also be retained. Their durable representation must be specified
without relying on one ambiguous status field.

## Activation workflow

Activation is a transaction over the Deployment's boot selection resources. The
conceptual operation must:

1. Open and validate the target Sysroot.
2. Acquire the required Sysroot and boot-resource locks.
3. Confirm that the target Deployment exists, is complete, and is eligible for
   boot.
4. Validate its Commit, Composefs image reference, `deploy.toml`, Kernel
   Artifact, Initramfs Artifact, and BLS entry data.
5. Ensure all resources required by the selected entry are durable and protected
   from GC.
6. Publish or update the Deployment's BLS Type #1 entry.
7. Apply the supported next-boot selection integration.
8. Record enough transaction state to recover from interruption.
9. Reconcile old and new selection references only after the new selection is
   safely published.

The exact order of BLS entry publication and next-boot selection depends on the
bootloader-independent contract. The operation must never expose a selected
entry whose required files are incomplete.

## Bootloader independence

Ostrya-admin manages the project's BLS Type #1 entries and associated boot
artifacts. It does not install, build, patch, replace, or modify the external
bootloader or its private configuration.

BLS describes entries; it does not by itself guarantee one universal
persistent-default-selection API across every bootloader. The activation design
must define a supported integration contract for each bootloader target without
crossing the project boundary into bootloader installation or private
configuration management.

A BLS entry being present is not, by itself, proof that it is the next-boot
default. The library must report selection state only when it can establish it
through the documented integration contract.

## Rollback

Rollback selects a retained older Deployment for a subsequent boot. It does not
reverse repository history, rewrite a Commit, or mutate the running root.

The rollback operation uses the same validation and activation safeguards as
ordinary activation. It must verify that the target Deployment and all required
repository, Composefs, Kernel Artifact, Initramfs Artifact, and BLS resources
remain available. The State's current `etc/` and `var/` remain unchanged;
Rollback selects an older Root/Commit, not an older configuration snapshot.

The boot-time component does not need to know that the selected Deployment is a
rollback. Ostrya-bootup resolves the Deployment identifier and assembles its
root using the same procedure as any other Deployment.

## Cancellation and failure

Before the selection publication point, a failed activation must leave the
previous next-boot selection intact. After publication begins, recovery must
determine whether the new or old selection is authoritative and reconcile
references without deleting either required boot path.

Cancellation must not interrupt a critical sequence in a way that leaves a
dangling selection. The API may support cancellation during validation and
staging, but once an atomic publication sequence begins it must either complete
or leave a recoverable transaction record.

## libostree comparison

OSTree's deployment writer updates deployment ordering and bootloader
configuration; its APIs include deployment-writing operations with retention
flags and options to add a Deployment without making it default. The CLI
deployment command describes creating a new default deployment for the next boot
and offers retention controls.

Ostrya adopts the separation between the currently booted Deployment and a
pending Deployment, the ability to retain rollback candidates, and the fact that
switching requires reboot. It defines a separate explicit activation operation
and a BLS/Kernel/Initramfs model that does not grant Admin ownership of the
bootloader itself.

Primary references:
- [OSTree deployment
  API](https://ostreedev.github.io/ostree/reference/ostree-Root-partition-mount-point.html)
- [OSTree deployment
  command](https://ostreedev.github.io/ostree/man/ostree-admin-deploy.html)
- [OSTree deployment
  documentation](https://github.com/ostreedev/ostree/blob/main/docs/deployment.md)

## Open questions

- What bootloader-independent mechanism identifies or sets the next-boot entry?
- How is a user-requested one-time boot distinguished from persistent default
  selection?
- Does the system support boot counting or attempt tracking, and which component
  owns it?
- How is activation serialized against firmware/bootloader entry reads and
  concurrent GC?
- What is the exact policy for retaining the previous booted Deployment after
  activation?
