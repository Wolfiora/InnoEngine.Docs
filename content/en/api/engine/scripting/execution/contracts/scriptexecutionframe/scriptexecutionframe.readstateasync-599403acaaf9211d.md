---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.599403acaaf9211db166c5977bae909ab6d56b27aebe9c4c0158e442eb0d4376
symbol: engine:Inno.Scripting.Execution.Contracts:M:Inno.Scripting.Execution.ScriptExecutionFrame.ReadStateAsync(Inno.Scripting.Execution.ScriptExecutionChannel,System.Threading.CancellationToken)
title: ScriptExecutionFrame.ReadStateAsync
kind: api
owners:
- Inno.Scripting.Execution.Contracts
apiSurface: source-clr
sourceFingerprint: 06df18d3b23c7819c179ebf29410d111fd547367b750a17c763f914453dc31d4
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `channel`:** The authenticated connection of the published worker.

**Parameter `cancellationToken`:** Cancels the exchange. A canceled exchange cannot be retried on the same channel.

## Returns

The detached world state, or null when the world exceeds the query's scene budget.
