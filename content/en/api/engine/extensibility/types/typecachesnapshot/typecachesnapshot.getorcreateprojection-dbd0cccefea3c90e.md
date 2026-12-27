---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.dbd0cccefea3c90e13cb06ea4dcf0b4b6142faca80662076234bc47716dc7217
symbol: engine:Inno.Extensibility.Types:M:Inno.Extensibility.Types.TypeCacheSnapshot.GetOrCreateProjection``1(System.Func{Inno.Extensibility.Types.TypeCacheSnapshot,``0})
title: TypeCacheSnapshot.GetOrCreateProjection
kind: api
owners:
- Inno.Extensibility.Types
apiSurface: source-clr
sourceFingerprint: 6a4192d3ba7c2d44712ec282bcff5d983418c5af4afcce12674ce0d7e1ca41a2
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Type parameters

**Type parameter `TProjection`:** The unique index type owned by the consumer. It must require no disposal.

## Parameters

**Parameter `create`:** Builds the index from this snapshot. A failed construction can be retried.

## Returns

The same index for all readers of this generation and projection type.

## Exceptions

**Exception `T:System.ArgumentNullException`:** The factory is null.

**Exception `T:System.InvalidOperationException`:** The factory returned null or recursively requested its own projection.
