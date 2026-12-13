---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.8f823ce50b0ec55c9a185b0c897348b4a76bde66c4ddacf0dcd2d6308093e154
symbol: engine:Inno.Core.IO:M:Inno.Core.IO.ProcessOwnedDirectory.RetireExitedAsync(System.String,System.Threading.CancellationToken)
title: ProcessOwnedDirectory.RetireExitedAsync
kind: api
owners:
- Inno.Core.IO
apiSurface: source-clr
sourceFingerprint: 29212a233e9e7a10a96fd8496414fa434978cd78da10fe02e4908443078aa634
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `root`:** The absolute producer-controlled root.

**Parameter `cancellationToken`:** Cancels between ownership checks or directory retirements.

## Returns

Completion after reclaimable payloads and metadata have been retired.
