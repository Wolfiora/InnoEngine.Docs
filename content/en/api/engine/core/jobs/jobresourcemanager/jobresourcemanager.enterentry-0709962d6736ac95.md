---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.0709962d6736ac952151ee76571e149fa148ff2b254c6fcf6dbd5c69bff5b75d
symbol: engine:Inno.Core.Jobs:M:Inno.Core.Jobs.JobResourceManager.EnterEntry(System.Threading.CancellationToken)
title: JobResourceManager.EnterEntry
kind: api
owners:
- Inno.Core.Jobs
apiSurface: source-clr
sourceFingerprint: 8103b19edaf7a0e15d878ff777e5b2f066af41960a1848b2aae7baea81b7c19a
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `cancellationToken`:** Requests shutdown of outstanding child processes and admission waits.

## Returns

The unique entry lease. Disposal cancels outstanding work and waits for exit confirmation.

## Exceptions

**Exception `T:System.InvalidOperationException`:** Another entry owns this process.
