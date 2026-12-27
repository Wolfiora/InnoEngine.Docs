---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.606e9ea723a00e3f0fcdac0a4656ff831edbcf61aeb5fd13d12357c51d847c46
symbol: engine:Inno.Core.Jobs:M:Inno.Core.Jobs.JobResourceClient.StartProcess(System.Diagnostics.ProcessStartInfo,System.Int32,System.Threading.CancellationToken)
title: JobResourceClient.StartProcess
kind: api
owners:
- Inno.Core.Jobs
apiSurface: source-clr
sourceFingerprint: 803ae557da93eacab12b108be3a49e4a24fedfc08f0e59a333e3ab7fe65b9f37
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `start`:** The worker launch settings. Jobs writes the granted quota into the child environment.

**Parameter `quota`:** The positive number of child capacity units required together.

**Parameter `cancellationToken`:** Cancels launch or terminates the running worker tree.

## Returns

A lease to dispose after protocol shutdown.

## Exceptions

**Exception `T:System.InvalidOperationException`:** The requested capacity is unavailable or launch failed.
