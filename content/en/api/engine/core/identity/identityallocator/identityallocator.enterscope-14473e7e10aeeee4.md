---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.14473e7e10aeeee459beaa39fe6f43ae4bd4c5a68d060259e4fbb006d66cbf49
symbol: engine:Inno.Core.Identity:M:Inno.Core.Identity.IdentityAllocator.EnterScope
title: IdentityAllocator.EnterScope
kind: api
owners:
- Inno.Core.Identity
apiSurface: source-clr
sourceFingerprint: ebde9a57f123a84e8234d40968b5ff5b248f85d747604f30d1ead6756c5cae45
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Returns

A strict last-in-first-out scope owned by the caller.

## Exceptions

**Exception `T:System.InvalidOperationException`:** Thrown when scopes are disposed out of order.

**Exception `T:System.ObjectDisposedException`:** The allocator has retired.
