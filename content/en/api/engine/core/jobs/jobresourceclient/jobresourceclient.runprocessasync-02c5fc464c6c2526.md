---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.02c5fc464c6c2526bd8d8dc35461369b366212bc86984901d8b915432672b381
symbol: engine:Inno.Core.Jobs:M:Inno.Core.Jobs.JobResourceClient.RunProcessAsync(System.Diagnostics.ProcessStartInfo,System.Func{System.Diagnostics.ProcessStartInfo,System.ValueTuple{System.Diagnostics.Process,System.IO.StreamReader,System.IO.StreamReader}},System.Int32,System.Threading.CancellationToken)
title: JobResourceClient.RunProcessAsync
kind: api
owners:
- Inno.Core.Jobs
apiSurface: source-clr
sourceFingerprint: 11b63733397783bacf0829d4de47f0396bd5eda5b04765e47e015520d2309aac
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `start`:** The exclusive tool settings. Jobs enables redirection and supplies the quota.

**Parameter `launcher`:** The platform creation boundary, or null for ordinary managed launch.

**Parameter `quota`:** The positive number of capacity units to reserve.

**Parameter `cancellationToken`:** Cancels a queued launch or terminates the running tree.

## Returns

The exit code and captured streams after all pumps retire.

## Exceptions

**Exception `T:System.ArgumentException`:** A noninteractive tool requests a standard input pipe.

**Exception `T:System.IO.InvalidDataException`:** A captured stream exceeded 16 MiB of decoded text.
