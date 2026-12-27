---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.b57a81d2dded830ce9d59add123dfc61d8df29509b1cc862ceb9a532a0df04cd
symbol: engine:Inno.Core.Execution:M:Inno.Core.Execution.IDedicatedThreads.StartThread(System.String,System.Threading.ThreadStart)
title: IDedicatedThreads.StartThread
kind: api
owners:
- Inno.Core.Execution
apiSurface: source-clr
sourceFingerprint: 74b42e0fc57514006f2905618402ad25dafdea8a736ff885bf6f9a067e5a47d1
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `name`:** The diagnostic thread name.

**Parameter `work`:** The worker loop stopped by the owner before disposal.

## Returns

A lease that joins the worker before returning capacity.

## Exceptions

**Exception `T:System.InvalidOperationException`:** No dedicated thread is available.
