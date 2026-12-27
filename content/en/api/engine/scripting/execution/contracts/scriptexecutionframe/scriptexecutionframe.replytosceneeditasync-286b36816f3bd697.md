---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.286b36816f3bd69700af4fed8dea08da94060d650e0f1a4eb9dbf404ec32ba78
symbol: engine:Inno.Scripting.Execution.Contracts:M:Inno.Scripting.Execution.ScriptExecutionFrame.ReplyToSceneEditAsync(Inno.Scripting.Execution.ScriptExecutionChannel,System.ReadOnlyMemory{System.Byte},System.Boolean,Inno.Scripting.Execution.ScriptExecutionControl,System.Threading.CancellationToken)
title: ScriptExecutionFrame.ReplyToSceneEditAsync
kind: api
owners:
- Inno.Scripting.Execution.Contracts
apiSurface: source-clr
sourceFingerprint: c53028e38d6c8928b0483a276fb8de5d2456607e62f2a7df7acc6f12a906d105
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `channel`:** The authenticated worker connection.

**Parameter `payload`:** The bounded receipt encoded by the scene owner.

**Parameter `changed`:** Whether this exchange changed the world, excluding readback and replayed receipts.

**Parameter `control`:** The ordered operation state of the connection.

**Parameter `cancellationToken`:** Cancels delivery without rolling back an applied edit.

## Returns

Completion after the acknowledgement has been sent.
