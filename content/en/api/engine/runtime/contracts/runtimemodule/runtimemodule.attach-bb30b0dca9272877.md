---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.bb30b0dca927287713d94dec4fffb79937458aacf1c41a05a9fcf0b745da6053
symbol: engine:Inno.Runtime.Contracts:M:Inno.Runtime.Contracts.RuntimeModule.Attach(Inno.Runtime.Contracts.RuntimeContext)
title: RuntimeModule.Attach
kind: api
owners:
- Inno.Runtime.Contracts
apiSurface: source-clr
sourceFingerprint: 43649f48e41c6263d33aa13138a4bc17a435106c163e01c8b956a6d8a6f4d4f4
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `context`:** The owner supplying infrastructure, content, services and dependencies.

## Exceptions

**Exception `T:System.InvalidOperationException`:** The module is already started.

## Remarks

The caller must own this instance before attachment. Failed attachment stops admission but leaves partial resources with that owner, which must drive Dispose through any pending retirement.
