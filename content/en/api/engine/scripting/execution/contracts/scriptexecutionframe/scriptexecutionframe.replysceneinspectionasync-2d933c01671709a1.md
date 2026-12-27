---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.2d933c01671709a1b5f94f85568ad8ee54848270636aa4c3fd53c27164a493c5
symbol: engine:Inno.Scripting.Execution.Contracts:M:Inno.Scripting.Execution.ScriptExecutionFrame.ReplySceneInspectionAsync(Inno.Scripting.Execution.ScriptExecutionChannel,Inno.Scripting.Execution.ScriptExecutionInspection,System.Func{System.Func{System.Threading.Tasks.Task},System.Threading.CancellationToken,System.Threading.Tasks.Task},System.Threading.CancellationToken)
title: ScriptExecutionFrame.ReplySceneInspectionAsync
kind: api
owners:
- Inno.Scripting.Execution.Contracts
apiSurface: source-clr
sourceFingerprint: 3bd298b21f8a7876ba5960a7d6cc476334cfea1480c0ebe37ebbc26d2b1adc33
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `channel`:** The authenticated worker connection.

**Parameter `inspection`:** The captured properties, if available.

**Parameter `schedule`:** The worker-owned scheduler. The returned task must represent the whole callback.

**Parameter `cancellationToken`:** Cancels delivery.

## Returns

Completion after the reply.
