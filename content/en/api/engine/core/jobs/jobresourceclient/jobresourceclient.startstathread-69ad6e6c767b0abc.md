---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.69ad6e6c767b0abc4dfa56cf6f2ff7fb69b0e382097c3802edcae82d6c06df01
symbol: engine:Inno.Core.Jobs:M:Inno.Core.Jobs.JobResourceClient.StartStaThread(System.String,System.Threading.ThreadStart)
title: JobResourceClient.StartStaThread
kind: api
owners:
- Inno.Core.Jobs
apiSurface: source-clr
sourceFingerprint: 77657e61c6df4619d694db36999ff2f22d8403a9df96f850ff3146ed62521239
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `name`:** The diagnostic thread name.

**Parameter `work`:** The apartment's entry point, owned through join.

## Returns

A dedicated thread lease retaining its grant until join.

## Exceptions

**Exception `T:System.InvalidOperationException`:** All dedicated threads have been claimed.
