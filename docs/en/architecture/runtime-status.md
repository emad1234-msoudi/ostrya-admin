# Runtime Status and Booted Deployment Detection {#runtime-status}

## Purpose

Ostrya-admin needs reliable runtime information to manage an online Sysroot.
Ostrya-admin owns status reporting and protection policy. Ostrya-bootup owns
boot-time root assembly and must provide evidence of the Deployment it
successfully entered.

## Distinct facts

The architecture distinguishes:

- **Booted Deployment:** currently backing the running root.
- **Next-boot Deployment:** intended target for a subsequent boot.
- **Prepared Deployments:** preparation completed, whether selected or not.
- **Retained Deployments:** kept for rollback or recovery.
- **Pinned Deployments:** explicitly protected from ordinary cleanup.

These facts are independent. Before reboot, booted and next-boot Deployments
may differ.

## Runtime evidence

A mutable `booted=true` field in `deploy.toml` is not authoritative.
Persistent metadata can be stale after interrupted boot or manual selection.

The runtime contract must bind a stable installation/Sysroot identity, the
Deployment ID, and successful completion of Ostrya-bootup's root-assembly
procedure. Exact record format, location, integrity, and lifecycle remain
unresolved. A runtime record under `/run` is a candidate, not an accepted
format.

## Boot-success boundary

For administrative purposes, boot succeeds when Ostrya-bootup completes
its required boot procedure and root assembly, including the defined root
transition. It does not certify that all later userspace services or
applications are healthy.

Success evidence must be published only after that boundary. Ostrya-admin
must not infer success merely because a Deployment ID appeared on the kernel
command line.

## Status API

A structured read-only status result should include, when available:

- Sysroot identity and online/offline mode.
- Booted Deployment and evidence validity.
- Next-boot selection and validation status.
- Deployment lifecycle, pin, and retention state.
- Active/incomplete transactions.
- Lock and recovery status.
- BLS entry and artifact consistency findings.

The API must distinguish a definite negative from unavailable or
inconsistent evidence. "Booted Deployment unknown" is not "nothing is
booted."

## Protection

When online booted identity cannot be established, destructive operations
that could affect a possibly booted Deployment must fail closed. GC and
removal protect booted and next-boot Deployments independently.

## Offline status

An offline target has no live booted Deployment from the perspective of the
host process. This does not prove the target machine is powered off or that
the target is not mounted by another running instance. Persistent metadata
can inform planning but must not be misrepresented as live runtime evidence.

## Reconciliation

Ostrya-admin may compare runtime evidence, persistent Deployment metadata,
BLS entries, and next-boot selection. Disagreement is surfaced as an
inconsistency. The library must not silently rewrite boot selection merely
to make metadata appear consistent.

## References

The distinction between booted and default Deployments is informed by
[ostree-admin-status](https://ostree.readthedocs.io/en/latest/man/ostree-admin-status.html)
and the [OstreeSysroot API](https://ostreedev.github.io/ostree/ostree-OstreeSysroot.html).
The Ostrya-bootup success-evidence contract is project-specific.

## Open decisions

- Success record format, location, and durability.
- Sysroot identity propagation into initramfs.
- Failed-boot counters and fallback policy.
- Offline detection of a possibly mounted live target.
- Reconciliation policy for contradictory evidence.
