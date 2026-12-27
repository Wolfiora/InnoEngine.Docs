---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.d27dd5bd3d1df50bbef8300126af37ee404abf06cf1296e19a948236b15219e0
symbol: engine:Inno.Core.Jobs:M:Inno.Core.Jobs.JobResourceClient.StartProcessAsync(System.Diagnostics.ProcessStartInfo,System.Int32,System.Threading.CancellationToken)
title: JobResourceClient.StartProcessAsync
kind: api
owners:
- Inno.Core.Jobs
apiSurface: source-clr
sourceFingerprint: c1918be3b4759c6984f79ac44851380e81479f6c9813ad81add2eaa881dfb585
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `start`:** The exclusive launch settings, including the caller's stream configuration.

**Parameter `quota`:** The positive number of child capacity units required together.

**Parameter `cancellationToken`:** Cancels queue admission or stops the running tree.

## Returns

The child lease after successful admission and launch.

## Exceptions

**Exception `T:System.InvalidOperationException`:** The admission queue is full or launch failed.
