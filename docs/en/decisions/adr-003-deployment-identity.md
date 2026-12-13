# ADR-003: Deployment Identity {#adr-003}

- **Status:** Accepted
- **Date:** 2026-12-13
- **Decision owner:** Project owner

## Context

A Commit identifies immutable repository content. Administrative lifecycle
needs to distinguish independently prepared Deployments even when they use
identical content.

## Decision

Each Deployment has its own identity distinct from its Commit checksum.
Multiple Deployments may reference the same Commit. A Deployment belongs
to exactly one State and has its own deploy.toml metadata record.

Deployment identity is stable for the lifetime of that Deployment and
unique within the Sysroot. The textual grammar, generator, path encoding,
and kernel command-line representation remain to be specified.

## Alternatives considered

- Use the Commit checksum as the Deployment ID.
- Enforce one Deployment per Commit.
- Use a path or directory inode as the only public identity.

These were rejected because they conflate repository content with lifecycle
instances or make identity depend on incidental storage representation.

## Consequences

GC and reference management must support many Deployments pointing to one
Commit and must not reclaim shared content while any protected Deployment
still references it. Metadata validation must verify State ownership and
Commit reference.

## Related documents

- [State and Deployment Model](../architecture/state-and-deployment-model.md)
- [Deployment Identity Specification](../specifications/deployment-identity.md)
- [deploy.toml Specification](../specifications/deploy-toml.md)
