---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.250bceb7b7c167bd9f7ac885a05c4af79d31d2501da41a0af806952c3faa7d31
symbol: engine:Inno.Scripting.Execution.Contracts:M:Inno.Scripting.Execution.ScriptExecutionFrame.CaptureAsync(Inno.Scripting.Execution.ScriptExecutionChannel,Inno.Scripting.Execution.ScriptExecutionSceneJournal,System.Boolean,System.Threading.CancellationToken)
title: ScriptExecutionFrame.CaptureAsync
kind: api
owners:
- Inno.Scripting.Execution.Contracts
apiSurface: source-clr
sourceFingerprint: b70d8c5bac4e78b0381867ee8163bf72a9d29df130f0c48e1f33749ebdb25da9
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `channel`:** The authenticated connection of the published worker.

**Parameter `journal`:** Matching receiver state for live checkpoints. Standalone previews omit it.

**Parameter `recovery`:** Request exact recovery for the same deployment only.

**Parameter `cancellationToken`:** Cancels the exchange. A canceled exchange cannot be retried on the same channel.

## Returns

The detached scene set, or null if the worker declined the capture.
