---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.536c8d47897e1d63d858fd023c436c768862b72bffa83e4a2ba730f0a86a0b58
symbol: engine:Inno.Core.Jobs:M:Inno.Core.Jobs.JobResourceClient.RunIOAsync(System.Func{System.Threading.Tasks.Task},System.Threading.CancellationToken)
title: JobResourceClient.RunIOAsync
kind: api
owners:
- Inno.Core.Jobs
apiSurface: source-clr
sourceFingerprint: dfe1b112a63af20f516be144e29d43e55dcb421f327a02e7339613d51bb32c7c
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `work`:** The asynchronous operation to observe through completion.

**Parameter `cancellationToken`:** Cancels admission before the callback starts.

## Returns

The callback completion, cancellation or failure.

## Exceptions

**Exception `T:System.InvalidOperationException`:** The asynchronous queue is full.
