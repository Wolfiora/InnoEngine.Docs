---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.81a84cb0c5fd270e56f1a57e24cb7e071656c440439ae2251d39cc71f8836114
symbol: engine:Inno.Extensibility.Types:M:Inno.Extensibility.Types.TypeRef.TryResolve(Inno.Extensibility.Types.TypeCacheSnapshot,System.Type@)
title: TypeRef.TryResolve
kind: api
owners:
- Inno.Extensibility.Types
apiSurface: source-clr
sourceFingerprint: 33ae9f68b2a614da1e2eba7265fbee817f9efced93962f0d04beb424738c3c8b
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `snapshot`:** The snapshot that defines the required assembly generation.

**Parameter `type`:** Receives the CLR type when resolved, or null when it is absent.

## Returns

Whether the non-empty reference resolves in the supplied snapshot.

## Exceptions

**Exception `T:System.ArgumentNullException`:** Thrown when `snapshot` is null.
