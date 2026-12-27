---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.7a933818064326809216e327df660bcbe1a8fadacb6aad56033ecc82b8a39a76
symbol: engine:Inno.Core.Jobs:M:Inno.Core.Jobs.JobResourceClient.StartEntry(System.Diagnostics.ProcessStartInfo,System.Threading.CancellationToken)
title: JobResourceClient.StartEntry
kind: api
owners:
- Inno.Core.Jobs
apiSurface: source-clr
sourceFingerprint: 0308cb514d0431d10e176166e3d3d2280aa2e00359a607495180d6f8a6e96881
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `start`:** The independent application's launch configuration.

**Parameter `cancellationToken`:** Cancels launch or stops the child before handoff.

## Returns

A lease eligible for transfer to an independent entry.

## Exceptions

**Exception `T:System.InvalidOperationException`:** Parent capacity is unavailable or the child could not start.
