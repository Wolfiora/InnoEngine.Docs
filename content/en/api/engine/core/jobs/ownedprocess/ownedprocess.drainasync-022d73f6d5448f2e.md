---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.022d73f6d5448f2e38b05a1ff9009c63809978de427814f6b55b3641b69def25
symbol: engine:Inno.Core.Jobs:M:Inno.Core.Jobs.OwnedProcess.DrainAsync(System.Threading.Tasks.Task[],System.Threading.CancellationToken)
title: OwnedProcess.DrainAsync
kind: api
owners:
- Inno.Core.Jobs
apiSurface: source-clr
sourceFingerprint: 4506879445841cf4c13b802fcc680e85092a6de1a033ccbbe027dbabe7d95c0f
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `pumps`:** Input and output tasks started before waiting for exit.

**Parameter `cancellationToken`:** Cancels the wait and requests termination of the owned tree.

## Returns

The exit code after all pumps have completed.

## Exceptions

**Exception `T:System.TimeoutException`:** A pipe remained open after exit or shutdown exceeded its deadline.
