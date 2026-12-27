---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.c002e6cef703d2c23e178f71cbde61b2166dc1f0de421f4c287c51c02663dabe
symbol: engine:Inno.Core.Jobs:M:Inno.Core.Jobs.JobResourceClient.ForEach``1(System.Collections.Generic.IEnumerable{``0},System.Threading.Tasks.ParallelOptions,System.Action{``0,System.Threading.Tasks.ParallelLoopState})
title: JobResourceClient.ForEach
kind: api
owners:
- Inno.Core.Jobs
apiSurface: source-clr
sourceFingerprint: 6432d8063433de726288b620d2552c74de91d067c038cd210a24ea82c5555379
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Type parameters

**Type parameter `T`:** The item type.

## Parameters

**Parameter `items`:** Independent inputs consumed by participating workers.

**Parameter `options`:** Parallelism ceiling and cancellation policy.

**Parameter `body`:** Item operation and access to the shared loop's stop state.
