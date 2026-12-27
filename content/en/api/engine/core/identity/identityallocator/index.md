---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.core-identity.identityallocator
symbol: engine:Inno.Core.Identity:T:Inno.Core.Identity.IdentityAllocator
title: IdentityAllocator
kind: api
owners:
- Inno.Core.Identity
apiSurface: source-clr
sourceFingerprint: c871ba9e38215ac8b9bcacb11da8e2d7dab87d513f2e1fd47eb511e3b9d802e0
outdatedFor: dc0d34bd5c9f1654947c502b9509f84361f043b7424bb17dba3db1d2f17afb6e
contracts:
- api.projects.inno-core-identity#lifecycle-and-failure-contracts

# Authoring metadata. Edit these fields and the explanation below.
source: FLwolfy
description: null
outdated: false
aliases: []
---

Use the allocator owned by the session that registered the object. Its domain qualifies each runtime ID so another session cannot resolve the same integer as that object.
