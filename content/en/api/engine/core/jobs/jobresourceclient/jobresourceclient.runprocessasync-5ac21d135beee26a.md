---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.5ac21d135beee26a385185b042014666b9d341e9e7b846a5f9a9d518aa441698
symbol: engine:Inno.Core.Jobs:M:Inno.Core.Jobs.JobResourceClient.RunProcessAsync(System.Diagnostics.ProcessStartInfo,System.Int32,System.Threading.CancellationToken)
title: JobResourceClient.RunProcessAsync
kind: api
owners:
- Inno.Core.Jobs
apiSurface: source-clr
sourceFingerprint: dcb1726ba6aa2d088e2c17b506c5f73672fed4298567f67556cb9f3415a44451
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `start`:** The exclusive tool settings. Jobs enables redirection and supplies the quota.

**Parameter `quota`:** The positive number of capacity units to reserve.

**Parameter `cancellationToken`:** Cancels a queued launch or terminates a running tree.

## Returns

The confirmed exit code and both streams, including nonzero tool exits.

## Exceptions

**Exception `T:System.OperationCanceledException`:** Cancellation stopped admission or execution.

**Exception `T:System.IO.InvalidDataException`:** A captured stream exceeded 16 MiB of decoded text.
