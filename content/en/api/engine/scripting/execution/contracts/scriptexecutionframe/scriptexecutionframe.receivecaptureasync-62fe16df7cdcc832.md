---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.62fe16df7cdcc83260e6f97f2dc899a242355d3159d350c27dab03436c86699e
symbol: engine:Inno.Scripting.Execution.Contracts:M:Inno.Scripting.Execution.ScriptExecutionFrame.ReceiveCaptureAsync(Inno.Scripting.Execution.ScriptExecutionChannel,Inno.Scripting.Execution.ScriptExecutionSceneJournal,System.Boolean,System.Threading.CancellationToken)
title: ScriptExecutionFrame.ReceiveCaptureAsync
kind: api
owners:
- Inno.Scripting.Execution.Contracts
apiSurface: source-clr
sourceFingerprint: 8c30688013321f81f848b5a0cbf680f568e8c9347e8fc0b4fc6262405aed0379
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `channel`:** The authenticated connection carrying the response.

**Parameter `journal`:** The baseline owned by this connection and direction, or null for full transfers.

**Parameter `recovery`:** Whether this request is restricted to the original deployment.

**Parameter `cancellationToken`:** Cancels the read and invalidates the connection.

## Returns

The detached scene set, or null if the worker declined the request.
