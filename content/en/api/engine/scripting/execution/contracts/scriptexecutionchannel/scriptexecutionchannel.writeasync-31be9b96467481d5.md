---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.31be9b96467481d5b55d1301b1158691389686510d01bfb92928427539166673
symbol: engine:Inno.Scripting.Execution.Contracts:M:Inno.Scripting.Execution.ScriptExecutionChannel.WriteAsync(System.ReadOnlyMemory{System.Byte},System.Threading.CancellationToken)
title: ScriptExecutionChannel.WriteAsync
kind: api
owners:
- Inno.Scripting.Execution.Contracts
apiSurface: source-clr
sourceFingerprint: ef09f21ff0a846a38379bea52d17ff1c4b45a800d2f15d24d3b48cf4c766e3e1
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `payload`:** The bounded nonempty frame payload.

**Parameter `cancellationToken`:** Cancels the pending write.

## Returns

A task that completes once the frame has been flushed.
