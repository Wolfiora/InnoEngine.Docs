---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.f089e3d8001fdf30d0b081003009f3d490fc55754aeba7cfeaa95c336d6720ec
symbol: engine:Inno.Scripting.Execution.Contracts:M:Inno.Scripting.Execution.ScriptExecutionFrame.AdvanceWithOutputAsync(Inno.Scripting.Execution.ScriptExecutionChannel,Inno.Scripting.Execution.ScriptExecutionIdentity,System.Single,System.ValueTuple{System.Int32,System.Int32},System.ReadOnlyMemory{System.Byte},System.Threading.CancellationToken)
title: ScriptExecutionFrame.AdvanceWithOutputAsync
kind: api
owners:
- Inno.Scripting.Execution.Contracts
apiSurface: source-clr
sourceFingerprint: 112fe497474c4001537a589c59206a4cb1ef65b3586a15baa2e23949488415ed
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `channel`:** The authenticated connection of the published worker.

**Parameter `identity`:** The generation bound to the connection by its handshake.

**Parameter `deltaTime`:** The finite, non-negative elapsed time in seconds.

**Parameter `size`:** Requested Game View dimensions in pixels within the detached image budget.

**Parameter `input`:** The detached input snapshot for this frame.

**Parameter `cancellationToken`:** Cancels the exchange. A canceled exchange cannot be retried on the same channel.

## Returns

Whether scene membership or hierarchy changed, an authenticated image when ready and the text input request.
