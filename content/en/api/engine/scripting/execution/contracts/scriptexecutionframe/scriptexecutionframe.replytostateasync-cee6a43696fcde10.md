---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.cee6a43696fcde10955fd9c436c9258a6ef052ea107594eb1dbd4d7163d8643b
symbol: engine:Inno.Scripting.Execution.Contracts:M:Inno.Scripting.Execution.ScriptExecutionFrame.ReplyToStateAsync(Inno.Scripting.Execution.ScriptExecutionChannel,Inno.Scripting.Execution.ScriptExecutionWorldState,System.Threading.CancellationToken)
title: ScriptExecutionFrame.ReplyToStateAsync
kind: api
owners:
- Inno.Scripting.Execution.Contracts
apiSurface: source-clr
sourceFingerprint: 18a4c9b426cb3b39bb57656da8b211b1ab656723e40b04d68f52c52dfa211a7b
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `channel`:** The authenticated connection to the launching Editor.

**Parameter `state`:** The world state captured by the runtime owner, or null when it exceeds the query's scene budget.

**Parameter `cancellationToken`:** Cancels the reply.

## Returns

Completion after the reply is sent.
