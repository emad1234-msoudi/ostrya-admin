# State and Deployment Identity Specification {#deployment-identity-specification}

## Status and scope

**Status: Draft specification.** This document defines identity semantics
required by the architecture while leaving concrete identifier encoding open for
owner ratification.

A State ID identifies an independent operating-system context. A Deployment ID
identifies one independently managed Deployment within a Sysroot. A Commit
checksum identifies immutable repository content. These identities are different
types and must never be substituted.

## Identity requirements

### State identity

A State ID must uniquely identify one State within its owning Sysroot. A State
may exist before any Deployment is created. Deleting a State is destructive and
must account for all Deployments and references that belong to it.

### Deployment identity

A Deployment ID must:

- be unique within its Sysroot;
- remain stable for the Deployment's lifetime;
- distinguish Deployments even when they reference the same Commit;
- be used consistently by metadata, administrative references, and the
  boot-selection contract;
- never be silently reassigned to a different Deployment;
- be safe to resolve through the selected Storage Layout mapping.

The uniqueness scope is the Sysroot, not the global set of all machines. An
imported installation must preserve its internal identity relationships.
Collision handling during clone/import remains TBD.

### Commit identity

The Commit identity is the canonical checksum/reference defined by Ostrya. It
identifies immutable repository content. It is not a Deployment ID and does not
identify a State.

One Commit may be referenced by multiple Deployments. Such Deployments remain
distinct and may belong to different States, have different durable boot
outcomes, boot entries, and artifact associations. Deployments in the same State
share that State's `etc/` and `var/`; no Deployment owns a private `etc/` upper.

## Identifier representation

The exact textual grammar, length, case rules, generation algorithm, entropy
requirements, and path encoding for State IDs and Deployment IDs are TBD.

Until that grammar is ratified, implementations must treat IDs as opaque values
supplied by the identity layer. They must not derive ordering, creation time, or
Commit identity from an ID's spelling.

An ID used in a path must be validated against the final path-component grammar
before filesystem access. Reject empty values, path separators, dot components,
parent traversal, NUL bytes, and encodings that could escape the designated
parent directory.

The final grammar must also be compatible with kernel command-line transport and
BLS filename restrictions. If a mapping or encoding is needed, it must be
reversible or collision-resistant and specified.

## Boot selection

The boot chain selects a Deployment ID for a boot attempt. The current
illustrative kernel parameter is:

~~~text
rd.ostrya.deployment=<deployment-id>
~~~

The parameter name, escaping, duplicate handling, maximum length, and transport
source remain part of the Admin/Bootup Contract and are not frozen by this
example.

Bootup must resolve exactly the selected Deployment ID. It must not interpret a
Commit checksum as a Deployment ID, choose a Deployment because it shares a
Commit, or silently fall back to another Deployment.

## Generation and reuse

The identity-generation algorithm must provide collision resistance appropriate
to the Sysroot's expected lifetime and scale. The final algorithm is TBD.

A Deployment ID must not be reused while any metadata, boot entry, transaction
record, retention reference, or diagnostic record can still refer to its
previous Deployment. Whether IDs may ever be reused after complete removal is
unresolved; the safe default is never to reuse them within a Sysroot.

## Validation and security

Identity comparisons must use the canonical representation. Case folding,
Unicode normalization, lossy conversion, and path decoding must not cause two
different IDs to alias.

Untrusted command-line and on-disk values must be length-bounded and validated
before use in filesystem paths or logs. The resolver must use directory-relative
safe filesystem operations or an equivalent mechanism that prevents symlink and
traversal escape.

## Open items

- State ID and Deployment ID textual grammar.
- Generation algorithm and collision handling.
- Path encoding and canonicalization rules.
- Clone/import identity behavior.
- Kernel command-line transport and maximum length.
- ID reuse policy after complete deletion.
