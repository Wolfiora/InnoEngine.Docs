---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.5c3b5b6f969d1063cff199dc916849bb94e793d62ab3afe287c0843ed08e781b
symbol: engine:Inno.Core.Jobs:T:Inno.Core.Jobs.JobProcessStatistics
title: JobProcessStatistics
kind: api
owners:
- Inno.Core.Jobs
apiSurface: source-clr
sourceFingerprint: d66fea3e33c39110d37c6d3869b842e2cfb22967fb01da645db120876856229b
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
