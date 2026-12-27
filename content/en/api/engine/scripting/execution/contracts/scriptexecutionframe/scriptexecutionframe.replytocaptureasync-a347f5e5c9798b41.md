---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.a347f5e5c9798b41898844de58b247f01a808b3319f5a0eb8c4e6f550cb7b21c
symbol: engine:Inno.Scripting.Execution.Contracts:M:Inno.Scripting.Execution.ScriptExecutionFrame.ReplyToCaptureAsync(Inno.Scripting.Execution.ScriptExecutionChannel,Inno.Scripting.Execution.ScriptExecutionSceneSet,Inno.Scripting.Execution.ScriptExecutionSceneJournal,System.Threading.CancellationToken)
title: ScriptExecutionFrame.ReplyToCaptureAsync
kind: api
owners:
- Inno.Scripting.Execution.Contracts
apiSurface: source-clr
sourceFingerprint: 78333adcb81a074df6b827b999b426557624e17722650c1a2ba6d4907020c48f
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `channel`:** The authenticated connection to the launching Editor.

**Parameter `sceneSet`:** The result of the owner-thread capture, or null when the worker declined it.

**Parameter `journal`:** Matching sender state for live checkpoints. Retain immutable bytes until the next capture.

**Parameter `cancellationToken`:** Cancels the reply.

## Returns

Completion after sending the reply.
