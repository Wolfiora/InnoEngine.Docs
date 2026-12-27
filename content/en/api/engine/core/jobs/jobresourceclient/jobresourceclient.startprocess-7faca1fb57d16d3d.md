---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.7faca1fb57d16d3d24c47b9e2853485d9908a1696b9c323570d00c405907a94e
symbol: engine:Inno.Core.Jobs:M:Inno.Core.Jobs.JobResourceClient.StartProcess(System.Diagnostics.ProcessStartInfo,System.Object,System.Int32,System.Threading.CancellationToken)
title: JobResourceClient.StartProcess
kind: api
owners:
- Inno.Core.Jobs
apiSurface: source-clr
sourceFingerprint: a02a9d984e25be3ff3d5c94556079254effaf32219b8db0a1c0987c469886a3e
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `start`:** The exclusive launch settings, including the caller's stream configuration.

**Parameter `group`:** The reference identity used by operations that must retain this child.

**Parameter `quota`:** The positive number of child capacity units required together.

**Parameter `cancellationToken`:** Cancels launch or stops the running tree.

## Returns

The child lease after successful admission and launch.
