---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.2e94fa0788fcf6cb13161d3d74e6ee9a940279798683db4e02873cf204cf0190
symbol: engine:Inno.Core.Jobs:M:Inno.Core.Jobs.JobResourceClient.RunShutdownAsync(System.Func{System.Threading.Tasks.Task},System.Threading.CancellationToken)
title: JobResourceClient.RunShutdownAsync
kind: api
owners:
- Inno.Core.Jobs
apiSurface: source-clr
sourceFingerprint: 5f3bd9b8b24dadf34b3af138cda6e7f060278f954bf2877c854109cf3dde4e27
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `work`:** The owner's asynchronous retirement protocol.

**Parameter `cancellationToken`:** Cancels admission before retirement starts.

## Returns

The observed retirement result.

## Exceptions

**Exception `T:System.InvalidOperationException`:** The retirement queue is full.
