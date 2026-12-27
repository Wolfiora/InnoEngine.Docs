---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.2e0135a192f581e8356bf8de0d9e63124f754e89b70f0b3c31a659ddc6966f38
symbol: engine:Inno.Scripting.Execution.Contracts:M:Inno.Scripting.Execution.ScriptExecutionControl.ExchangeAsync(Inno.Scripting.Execution.ScriptExecutionChannel,Inno.Scripting.Execution.ScriptExecutionOperation,System.Int32,System.ReadOnlyMemory{System.Byte},Inno.Scripting.Execution.ScriptExecutionViewports,Inno.Scripting.Execution.ScriptExecutionSceneNavigation,System.Threading.CancellationToken)
title: ScriptExecutionControl.ExchangeAsync
kind: api
owners:
- Inno.Scripting.Execution.Contracts
apiSurface: source-clr
sourceFingerprint: fbf823295162c812e7415d4550522b432c58ea4c21c571fa9c6fe9968f52eaef
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `channel`:** The generation's private channel.

**Parameter `operation`:** The requested simulation barrier.

**Parameter `frames`:** The positive fixed-step count for a step, or zero for other operations.

**Parameter `input`:** The snapshot for the next frame only.

**Parameter `viewports`:** Requested viewport dimensions; hidden viewports are absent.

**Parameter `sceneNavigation`:** Output-local camera input for a visible Scene viewport, independent of simulation input.

**Parameter `cancellationToken`:** Cancels the connection on interruption.

## Returns

The worker's completed frame and current presentation state.
