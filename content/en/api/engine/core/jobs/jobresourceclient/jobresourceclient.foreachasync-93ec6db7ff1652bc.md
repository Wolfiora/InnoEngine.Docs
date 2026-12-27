---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.93ec6db7ff1652bcdb71786919638cafc9cd471d93e983db09efe2230817bf76
symbol: engine:Inno.Core.Jobs:M:Inno.Core.Jobs.JobResourceClient.ForEachAsync``1(System.Collections.Generic.IEnumerable{``0},System.Threading.Tasks.ParallelOptions,System.Func{``0,System.Threading.CancellationToken,System.Threading.Tasks.ValueTask})
title: JobResourceClient.ForEachAsync
kind: api
owners:
- Inno.Core.Jobs
apiSurface: source-clr
sourceFingerprint: df96d0e07964832c70a2e8f82a28dea6d47e1cbbbceb6cf1a0493d33b41ced80
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Type parameters

**Type parameter `T`:** The item type.

## Parameters

**Parameter `items`:** The source sequence, consumed until completion or cancellation.

**Parameter `options`:** The caller's concurrency ceiling and cancellation policy.

**Parameter `body`:** The asynchronous item operation.

## Returns

Completion after all admitted items retire, including failure or cancellation.
