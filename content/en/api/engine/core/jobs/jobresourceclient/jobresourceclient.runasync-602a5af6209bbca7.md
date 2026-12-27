---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.602a5af6209bbca75a804baaf1a8b9d49f15a2965b43b536eb30a084c25fb99c
symbol: engine:Inno.Core.Jobs:M:Inno.Core.Jobs.JobResourceClient.RunAsync``1(System.Func{``0},System.Threading.CancellationToken)
title: JobResourceClient.RunAsync
kind: api
owners:
- Inno.Core.Jobs
apiSurface: source-clr
sourceFingerprint: e2aa3581379605666f581ec83df4187488f38a0003d5d6e449f2a86d79a5474c
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Type parameters

**Type parameter `T`:** The result transferred back to the owner.

## Parameters

**Parameter `work`:** The operation to run after admission.

**Parameter `cancellationToken`:** Cancels queued work. Running callbacks own cooperative cancellation.

## Returns

The operation result, cancellation or failure.

## Exceptions

**Exception `T:System.InvalidOperationException`:** The bounded submission queue is full.
