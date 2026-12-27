---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.bdbc50f414249f6fb2481c39983f0758528affa3a28840f877d9e9bc35a3b5bb
symbol: engine:Inno.Core.Execution:M:Inno.Core.Execution.ExecutionBindingManager.TryGet``2(``1@)
title: ExecutionBindingManager.TryGet
kind: api
owners:
- Inno.Core.Execution
apiSurface: source-clr
sourceFingerprint: c860cb3f23887a3c352f30e6f9b7fab4408b1a162435a4895958cb3c9ba660c1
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

**Parameter `value`:** The borrowed value when available, otherwise its default value.

## Returns

Whether this caller may access the binding.

## Exceptions

**Exception `T:System.InvalidOperationException`:** A different service contract has already claimed this key.
