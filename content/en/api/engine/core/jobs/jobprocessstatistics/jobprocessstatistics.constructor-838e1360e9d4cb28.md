---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.838e1360e9d4cb28ef62e08eaa574d57b5e545b2530e63edafe081ae6e6c5363
symbol: engine:Inno.Core.Jobs:M:Inno.Core.Jobs.JobProcessStatistics.#ctor(System.Int32,System.Int32,System.Int32,System.Int64,System.TimeSpan,System.Int32)
title: JobProcessStatistics.Constructor
kind: api
owners:
- Inno.Core.Jobs
apiSurface: source-clr
sourceFingerprint: 96b59cba3fd63fdefc746761797e3f0db8280e2c91f605c44f049d4eae72e027
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `processes`:** Entry and attached child count at the start of sampling.

**Parameter `unavailable`:** Number of those processes omitted from the usage totals.

**Parameter `threads`:** Total live operating system threads across sampled processes.

**Parameter `residentBytes`:** Summed working sets, including shared pages in each process that maps them.

**Parameter `cpuTime`:** Cumulative CPU time of the sampled live processes. The sum may decrease when a child exits.

**Parameter `pending`:** Number of child launches waiting for admission or still starting.
