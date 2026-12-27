---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.4904ca20c64d38212c328153032e85918544ccce390f9f93d37eb631939213ea
symbol: engine:Inno.Storage.Runtime:M:Inno.Storage.Runtime.StorageModule.WriteAsync(Inno.Storage.StorageKey,System.ReadOnlyMemory{System.Byte},System.Threading.CancellationToken)
title: StorageModule.WriteAsync
kind: api
owners:
- Inno.Storage.Runtime
apiSurface: source-clr
sourceFingerprint: 0146d5b0aeaaf88e6f0e46224af2d7fb0bf6fb7f9aa60a1dd454bf0993cb51d8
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

A task that completes after the value is durably replaced.
