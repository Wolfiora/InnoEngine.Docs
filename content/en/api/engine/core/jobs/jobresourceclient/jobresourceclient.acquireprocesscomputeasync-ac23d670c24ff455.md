---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.ac23d670c24ff455c87d80b7eee3c34ead952f07e7bf79c0290e59640813bc9e
symbol: engine:Inno.Core.Jobs:M:Inno.Core.Jobs.JobResourceClient.AcquireProcessComputeAsync(System.String,System.Int32,System.Threading.CancellationToken)
title: JobResourceClient.AcquireProcessComputeAsync
kind: api
owners:
- Inno.Core.Jobs
apiSurface: source-clr
sourceFingerprint: 63f50b1b00bb606e13d6fed65a804b5f704b09ff83f245a3ff3e27c45d2f2b70
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `role`:** A stable process-wide protocol name distinct from Frame, Background and IO.

**Parameter `maximumQuota`:** The role's fixed positive ceiling within the child process capacity.

**Parameter `cancellationToken`:** Cancels a queued request before admission.

## Returns

An owned lease. Launch the child with its granted quota and release after reply or confirmed exit.

## Exceptions

**Exception `T:System.ArgumentException`:** The name is empty or reserved, or the quota is outside the process limit.

**Exception `T:System.InvalidOperationException`:** The role limit conflicts with an earlier declaration, or a role or queue limit was reached.

**Exception `T:System.OperationCanceledException`:** The request was canceled before admission.
