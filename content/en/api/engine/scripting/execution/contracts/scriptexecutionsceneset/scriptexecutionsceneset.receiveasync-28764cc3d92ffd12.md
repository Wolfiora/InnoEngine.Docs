---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.28764cc3d92ffd129f0a37cbec79f83e93b1bf5ec7369a052ae2badcec706052
symbol: engine:Inno.Scripting.Execution.Contracts:M:Inno.Scripting.Execution.ScriptExecutionSceneSet.ReceiveAsync(Inno.Scripting.Execution.ScriptExecutionChannel,Inno.Scripting.Execution.ScriptExecutionSceneJournal,System.Threading.CancellationToken)
title: ScriptExecutionSceneSet.ReceiveAsync
kind: api
owners:
- Inno.Scripting.Execution.Contracts
apiSurface: source-clr
sourceFingerprint: 3dda9cf0c8c53de57fe715a758252d0f7972e6dce9e410f5d3706662dd88f38b
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `channel`:** The authenticated connection transferring the scene payload.

**Parameter `journal`:** Matching receiver state for ordered checkpoint transfers, or null for standalone payloads.

**Parameter `cancellationToken`:** Cancels reception.

## Returns

The ordered scene set, or null when the peer closed before transferring a set.
