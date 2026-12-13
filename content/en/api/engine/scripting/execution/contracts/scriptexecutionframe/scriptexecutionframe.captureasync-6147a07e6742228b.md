---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.6147a07e6742228ba0d9431c2bcb5c694950210bcef749464f6c6b0a4df7c92d
symbol: engine:Inno.Scripting.Execution.Contracts:M:Inno.Scripting.Execution.ScriptExecutionFrame.CaptureAsync(Inno.Scripting.Execution.ScriptExecutionChannel,Inno.Scripting.Execution.ScriptExecutionSceneJournal,System.Threading.CancellationToken)
title: ScriptExecutionFrame.CaptureAsync
kind: api
owners:
- Inno.Scripting.Execution.Contracts
apiSurface: source-clr
sourceFingerprint: 0c97cf2c333266e6481e291005f8d1c57cbb4a77155ddd96f933984bc0c840a7
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `channel`:** The authenticated connection of the published worker.

**Parameter `journal`:** Matching receiver state for live checkpoints. Standalone previews omit it.

**Parameter `cancellationToken`:** Cancels the exchange. A canceled exchange cannot be retried on the same channel.

## Returns

The detached scene set, or null if the worker declined the capture.
