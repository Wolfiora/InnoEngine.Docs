---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.db43bfb139fcb9ccdf7d62f207e9c5898113a4695493a0ab2e6330a3b5e508e6
symbol: scripting:Inno.Runtime.Contracts:M:InnoEngine.Runtime.RuntimeModule.Attach(InnoEngine.Runtime.RuntimeContext)
title: RuntimeModule.Attach
kind: api
owners:
- Inno.Runtime.Contracts
apiSurface: editor-script
sourceFingerprint: 33005ddd31363c533376e24b8879704bdc9c26c252559736b5041f517183c86d
apiScope: Runtime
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
