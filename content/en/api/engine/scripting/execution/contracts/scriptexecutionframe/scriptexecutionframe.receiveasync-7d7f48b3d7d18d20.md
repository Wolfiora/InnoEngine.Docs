---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.7d7f48b3d7d18d20e575ec64828d2adc95c5293b4b45adc1753f31938e412ed2
symbol: engine:Inno.Scripting.Execution.Contracts:M:Inno.Scripting.Execution.ScriptExecutionFrame.ReceiveAsync(Inno.Scripting.Execution.ScriptExecutionChannel,System.Threading.CancellationToken)
title: ScriptExecutionFrame.ReceiveAsync
kind: api
owners:
- Inno.Scripting.Execution.Contracts
apiSurface: source-clr
sourceFingerprint: 98256379d770eefbe218e1ee7d71c1ea3ec15406231a8c0866184dccc0a3a756
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `channel`:** The authenticated connection to the launching Editor.

**Parameter `cancellationToken`:** Cancels reception.

## Returns

The command, elapsed time, detached input and requested output size. Null indicates the Editor closed the connection.
