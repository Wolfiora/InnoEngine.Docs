---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.622234bbabec546f46f125270e269de41d9a164e649d5f0e627cd50d35a710d7
symbol: engine:Inno.Core.Jobs:M:Inno.Core.Jobs.JobResourceClient.RunIOAsync``1(System.Func{System.Threading.Tasks.Task{``0}},System.Threading.CancellationToken)
title: JobResourceClient.RunIOAsync
kind: api
owners:
- Inno.Core.Jobs
apiSurface: source-clr
sourceFingerprint: 7886afd357cccc0cdd8d9a04ef7e41271cd7d6e35e03d1c13db9094a93a3335d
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
