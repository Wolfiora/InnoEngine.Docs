---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.b064de00afa388a47423be84f6b1da1964edfd1ddd6370228445c4d28a83ee8b
symbol: engine:Inno.Core.Execution:M:Inno.Core.Execution.ExecutionBindingManager.Enter``2(``1,System.Boolean)
title: ExecutionBindingManager.Enter
kind: api
owners:
- Inno.Core.Execution
apiSurface: source-clr
sourceFingerprint: e07a81fa3d31b8e5abe0a5fada0ae57ff88ae20c35f0752847993d0af046bcdd
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Type parameters

**Type parameter `TKey`:** The private key type of the declaring service.

**Type parameter `TValue`:** The service contract associated with this key.

## Parameters

**Parameter `value`:** The borrowed value exposed for this operation.

**Parameter `threadAffine`:** Whether access and retirement require the entering thread.

## Returns

A strict last-in-first-out scope that clears inherited references upon disposal.

## Exceptions

**Exception `T:System.ArgumentNullException`:** The value is null.

**Exception `T:System.InvalidOperationException`:** A different service contract has already claimed this key.

**Exception `T:System.ObjectDisposedException`:** The active session has retired.
