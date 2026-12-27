---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.a4d27a0508c801b25152e4818b0ee45fe285d68abd35b6cff7867b5a3538ec7f
symbol: engine:Inno.Core.Jobs:M:Inno.Core.Jobs.JobResourceClient.RunAsync(System.Action,System.Threading.CancellationToken)
title: JobResourceClient.RunAsync
kind: api
owners:
- Inno.Core.Jobs
apiSurface: source-clr
sourceFingerprint: 9c93a621eeb43c731b85447c3003ede10e35ffe52a61cabaedbacf6cf2a2c232
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `work`:** The operation to execute once admitted.

**Parameter `cancellationToken`:** Cancels admission before the callback starts.

## Returns

The callback completion, cancellation or failure.

## Exceptions

**Exception `T:System.InvalidOperationException`:** The background queue is full.
