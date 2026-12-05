---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.eea0eb9e242c1a2750c9e94df6fad7547ccef0bd96ea47432285975125c78dbf
symbol: engine:Inno.Runtime.Contracts:M:Inno.Runtime.Contracts.RuntimeSubsystemBinding.For``1(System.Func{Inno.Runtime.Contracts.RuntimeSubsystemContext,``0})
title: RuntimeSubsystemBinding.For
kind: api
owners:
- Inno.Runtime.Contracts
apiSurface: source-clr
sourceFingerprint: 853c66984a53c85682ae1a75ad72d9a1c953768c5b0ab33cbe83139521cf1d91
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Type parameters

**Type parameter `T`:** The concrete subsystem bearing the lifecycle declaration.

## Parameters

**Parameter `construct`:** Constructs the implementation using the selected backend or owned inputs.

## Returns

A binding with the same declaration used by type-catalog discovery.

## Exceptions

**Exception `T:System.InvalidOperationException`:** The implementation has no subsystem declaration.
