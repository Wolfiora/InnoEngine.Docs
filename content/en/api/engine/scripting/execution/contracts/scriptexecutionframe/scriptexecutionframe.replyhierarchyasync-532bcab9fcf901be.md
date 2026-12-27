---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.532bcab9fcf901be61fca462cd06630b0104ff16c647ed7c52531fb23d077dc1
symbol: engine:Inno.Scripting.Execution.Contracts:M:Inno.Scripting.Execution.ScriptExecutionFrame.ReplyHierarchyAsync(Inno.Scripting.Execution.ScriptExecutionChannel,Inno.Scripting.Execution.ScriptExecutionHierarchy,Inno.Scripting.Execution.ScriptExecutionHierarchy,System.Int64,System.Threading.CancellationToken)
title: ScriptExecutionFrame.ReplyHierarchyAsync
kind: api
owners:
- Inno.Scripting.Execution.Contracts
apiSurface: source-clr
sourceFingerprint: 7c1ddd9e5594f87ef450df4f5c5126a932cfb0d3c489bae3c36a51852f438aeb
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `channel`:** The worker connection.

**Parameter `hierarchy`:** The detached hierarchy, or null when unavailable.

**Parameter `previous`:** The previously sent hierarchy on this connection.

**Parameter `baseSequence`:** The acknowledged hierarchy publication sequence from the request.

**Parameter `cancellationToken`:** Cancels delivery.

## Returns

Completion after delivery.
