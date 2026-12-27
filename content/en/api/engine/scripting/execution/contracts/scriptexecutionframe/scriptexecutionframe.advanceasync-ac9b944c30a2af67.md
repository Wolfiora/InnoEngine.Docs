---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.ac9b944c30a2af675903e77b4cd10b588f067b2c634e9a83401887b2899ed8e0
symbol: engine:Inno.Scripting.Execution.Contracts:M:Inno.Scripting.Execution.ScriptExecutionFrame.AdvanceAsync(Inno.Scripting.Execution.ScriptExecutionChannel,System.Single,System.ReadOnlyMemory{System.Byte},System.Threading.CancellationToken)
title: ScriptExecutionFrame.AdvanceAsync
kind: api
owners:
- Inno.Scripting.Execution.Contracts
apiSurface: source-clr
sourceFingerprint: 02f182c11570d0cccca878066aaa2d24964af4e9d11bcb099413e1106021bd08
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `channel`:** The authenticated connection of the published worker.

**Parameter `deltaTime`:** The non-negative finite elapsed time in seconds.

**Parameter `input`:** The detached input snapshot for this frame. Empty represents a frame without input.

**Parameter `cancellationToken`:** Cancels the exchange. A canceled exchange cannot be retried on the same channel.

## Returns

Whether the hierarchy changed and the current text input request, if any.
