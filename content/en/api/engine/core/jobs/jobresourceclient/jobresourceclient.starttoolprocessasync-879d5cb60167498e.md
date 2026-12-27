---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.879d5cb60167498e818e4f1bf24510560c5f1f2c2801bfa0784f72b6c77a240f
symbol: engine:Inno.Core.Jobs:M:Inno.Core.Jobs.JobResourceClient.StartToolProcessAsync(System.Diagnostics.ProcessStartInfo,System.Boolean,System.Threading.CancellationToken)
title: JobResourceClient.StartToolProcessAsync
kind: api
owners:
- Inno.Core.Jobs
apiSurface: source-clr
sourceFingerprint: f83c0c53bc9a98605da8b170a02de828a54e7933d17bb6b84cf6276063e0b202
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `start`:** The exclusive tool settings. Jobs supplies the granted concurrency to the child.

**Parameter `allowParallelism`:** Allows up to four units when available; otherwise the tool receives one unit.

**Parameter `cancellationToken`:** Cancels a queued launch or terminates a running tree.

## Returns

The child lease after admission and launch.

## Exceptions

**Exception `T:System.InvalidOperationException`:** The queue is full, launch fails, or the minimum cannot fit alongside a retained child.
