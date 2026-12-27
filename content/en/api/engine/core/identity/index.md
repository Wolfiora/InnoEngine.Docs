---
uid: api.directory.engine.core.identity
title: "Identity"
kind: landing
owners: []
---

# Identity

Find types in this project category. Each type links to its exact declarations and member contracts.

## Types

| Type | Purpose |
| --- | --- |
| [Identity](identity/index.md) | Identity payload for an object, carrying persistent id and runtime id. |
| [IdentityAllocator](identityallocator/index.md) | Owns the persistent-to-runtime identity map for one isolated runtime session. |
| [IdentityDomainID](identitydomainid/index.md) | Identifies one isolated runtime identity namespace within the current process. |
| [IdentityDomainManager](identitydomainmanager/index.md) | Issues non-reusable identity domains for the process lifetime. |
| [IdentityObject](identityobject/index.md) | Provides instance-owned persistent and session-local identity state managed by an T:Inno.Core.Identity.IdentityAllocator. |
| [RuntimeIdentity](runtimeidentity/index.md) | Addresses a live identity object within one explicitly identified runtime domain. |

