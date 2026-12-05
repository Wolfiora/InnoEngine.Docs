---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.859ec080da7d33b5683c9ccc7809d96c6a62250fdc272104db3d301bacb126a1
symbol: engine:Inno.Adapter.Storage:M:Inno.Adapter.Storage.TransientApplicationStorage.WriteAsync(Inno.Storage.StorageKey,System.ReadOnlyMemory{System.Byte},System.Threading.CancellationToken)
title: TransientApplicationStorage.WriteAsync
kind: api
owners:
- Inno.Adapter.Storage
apiSurface: source-clr
sourceFingerprint: dfe08d76f1835e3eb5ff5b1f5d4bf1ef99bb17febe265427b07978b0fcc0933a
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `key`:** The sandbox-relative storage key.

**Parameter `value`:** The complete value to commit.

**Parameter `cancellationToken`:** Cancellation requested by the caller.

## Returns

A task that completes after atomic replacement under the selected sandbox's retention policy.

## Exceptions

**Exception `T:System.IO.IOException`:** Capacity is exhausted; the previous value remains unchanged.
