---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.2aa073959b1ce1d300de800dde44a53c28cbd85563a2792326e9826b425ea423
symbol: engine:Inno.Core.Execution:M:Inno.Core.Execution.IBackgroundJobs.RunIOAsync``1(System.Func{System.Threading.Tasks.Task{``0}},System.Threading.CancellationToken)
title: IBackgroundJobs.RunIOAsync
kind: api
owners:
- Inno.Core.Execution
apiSurface: source-clr
sourceFingerprint: 005c1c22063261b09884bd5102ce4f10891d42c02ca50f642f30b76b6782d204
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Type parameters

**Type parameter `T`:** The result transferred back to the owner.

## Parameters

**Parameter `work`:** The asynchronous callback. The owner retains its resources until completion.

**Parameter `cancellationToken`:** Cancels queued work. Running callbacks own cooperative cancellation.

## Returns

The asynchronous result, cancellation or failure.

## Exceptions

**Exception `T:System.InvalidOperationException`:** The bounded submission queue is full.
