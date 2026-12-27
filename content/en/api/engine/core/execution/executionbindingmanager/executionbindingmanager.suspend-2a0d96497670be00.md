---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.2a0d96497670be00feb663fed56a8f5b666a89936b36a0517860300d1f5fe679
symbol: engine:Inno.Core.Execution:M:Inno.Core.Execution.ExecutionBindingManager.Suspend``2
title: ExecutionBindingManager.Suspend
kind: api
owners:
- Inno.Core.Execution
apiSurface: source-clr
sourceFingerprint: 5dc92c36d210f3d9ffd2c24aa435e1f7586e082490571a16cb9615e5357a8216
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Type parameters

**Type parameter `TKey`:** The private key type of the declaring service.

**Type parameter `TValue`:** The service contract associated with this key.

## Returns

A strict last-in-first-out scope that restores the previous binding.

## Exceptions

**Exception `T:System.InvalidOperationException`:** A different service contract has already claimed this key.
