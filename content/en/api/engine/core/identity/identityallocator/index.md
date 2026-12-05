---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.core-identity.identityallocator
symbol: engine:Inno.Core.Identity:T:Inno.Core.Identity.IdentityAllocator
title: IdentityAllocator
kind: api
owners:
- Inno.Core.Identity
apiSurface: source-clr
sourceFingerprint: 4cba44bdc6109482df37977e345b6d05db8502e82a6a8644e6e8c08e8fdf55e2
outdatedFor: 41055bec7be316f26aa0fa678b5605a3db3b72a82c0996be50d1785de022172d
contracts:
- api.projects.inno-core-identity#lifecycle-and-failure-contracts

# Authoring metadata. Edit these fields and the explanation below.
source: FLwolfy
description: null
outdated: false
aliases: []
---

Use the allocator owned by the session that registered the object. Its domain qualifies each runtime ID so another session cannot resolve the same integer as that object.
