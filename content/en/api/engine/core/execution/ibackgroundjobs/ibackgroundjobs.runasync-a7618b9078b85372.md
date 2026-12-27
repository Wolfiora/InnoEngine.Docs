---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.a7618b9078b85372b035d279fdb383cdc69880dc33558072d5be610242ff70c5
symbol: engine:Inno.Core.Execution:M:Inno.Core.Execution.IBackgroundJobs.RunAsync``1(System.Func{``0},System.Threading.CancellationToken)
title: IBackgroundJobs.RunAsync
kind: api
owners:
- Inno.Core.Execution
apiSurface: source-clr
sourceFingerprint: 8a9b32a666b9e3a5c71bc996ecfcab7ba58ca60e1f16664a6ac179a95448f050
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
