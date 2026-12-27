---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.10b4d1eedba6ddb6d85099db1b2f272ee55a4d9cc99d47b884eb79f9ab690b04
symbol: engine:Inno.Core.Jobs:M:Inno.Core.Jobs.JobResourceManager.ConfigureCompute(System.Int32,System.Boolean)
title: JobResourceManager.ConfigureCompute
kind: api
owners:
- Inno.Core.Jobs
apiSurface: source-clr
sourceFingerprint: 90ce6868b0b0b7ab221991e5b0edda0df2f765af5da71c73c4a8c46137c1a652
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `capacity`:** The requested units, clamped between one and `P:Inno.Core.Jobs.JobResourceClient.maximumComputeCapacity`.

**Parameter `isPlaying`:** Reserves one unit for frame workers during Play whenever more than one unit is available.
