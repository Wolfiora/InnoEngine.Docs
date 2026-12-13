---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.eafc8ce2190af12e7b3e6b5ede648e7128089776ea1058c6cf8134f0d1795579
symbol: engine:Inno.Scripting.Execution.Contracts:M:Inno.Scripting.Execution.ScriptExecutionFrame.RestorePreparationAsync(Inno.Scripting.Execution.ScriptExecutionChannel,Inno.Scripting.Execution.ScriptExecutionSceneSet,Inno.Scripting.Execution.ScriptExecutionSceneJournal,System.Threading.CancellationToken)
title: ScriptExecutionFrame.RestorePreparationAsync
kind: api
owners:
- Inno.Scripting.Execution.Contracts
apiSurface: source-clr
sourceFingerprint: 89ed9596962a8ea314a19fb2aaabf6dc640e0803ad0df62a5b6f03e5a4f32a5f
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `channel`:** The authenticated connection of the prepared candidate.

**Parameter `sceneSet`:** The detached scenes to restore using the candidate's frozen generation.

**Parameter `journal`:** The sender state established when preparing the candidate, or null for a full transfer.

**Parameter `cancellationToken`:** Cancels the exchange. A canceled exchange cannot be retried on the same channel.

## Returns

Completion after the candidate acknowledges restoration.
