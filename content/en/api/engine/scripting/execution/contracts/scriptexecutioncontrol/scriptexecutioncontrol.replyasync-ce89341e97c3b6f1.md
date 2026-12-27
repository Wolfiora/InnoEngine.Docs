---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.ce89341e97c3b6f1036a33a73b80aeba223169e3f1bbe1fc33a17efd06036c09
symbol: engine:Inno.Scripting.Execution.Contracts:M:Inno.Scripting.Execution.ScriptExecutionControl.ReplyAsync(Inno.Scripting.Execution.ScriptExecutionChannel,Inno.Scripting.Execution.ScriptExecutionReceipt,System.Threading.CancellationToken)
title: ScriptExecutionControl.ReplyAsync
kind: api
owners:
- Inno.Scripting.Execution.Contracts
apiSurface: source-clr
sourceFingerprint: 8f6e6d60dc4f38f977b84ee14e793bdb3664181724a0d874a27c77002f498e95
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `channel`:** The worker connection.

**Parameter `receipt`:** Detached presentation and frame data.

**Parameter `cancellationToken`:** Cancels the connection on interruption.

## Returns

Completion after the acknowledgement has been flushed.
