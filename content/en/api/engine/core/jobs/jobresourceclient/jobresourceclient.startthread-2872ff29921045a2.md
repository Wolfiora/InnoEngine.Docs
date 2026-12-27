---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.2872ff29921045a2528f5fb1be89c0275eba37bbc2f7400dfb59d6cd8f5504ab
symbol: engine:Inno.Core.Jobs:M:Inno.Core.Jobs.JobResourceClient.StartThread(System.String,System.Threading.ThreadStart)
title: JobResourceClient.StartThread
kind: api
owners:
- Inno.Core.Jobs
apiSurface: source-clr
sourceFingerprint: f75937e9c35075af70e089bb5db5371703c485a54dc85dfda29682f63568724a
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `name`:** The diagnostic thread name.

**Parameter `work`:** The worker loop stopped by the owner before disposal.

## Returns

The lease retained until confirmed termination.

## Exceptions

**Exception `T:System.InvalidOperationException`:** All dedicated threads have been claimed.
