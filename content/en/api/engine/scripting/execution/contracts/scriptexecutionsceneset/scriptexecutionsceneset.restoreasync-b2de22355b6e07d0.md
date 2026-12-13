---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.b2de22355b6e07d0b950aa7d16ae1114b1262cd276774496b31b0a69dac25083
symbol: engine:Inno.Scripting.Execution.Contracts:M:Inno.Scripting.Execution.ScriptExecutionSceneSet.RestoreAsync(Inno.Scripting.Execution.ScriptExecutionChannel,Inno.Scripting.Execution.ScriptExecutionSceneJournal,System.Threading.CancellationToken)
title: ScriptExecutionSceneSet.RestoreAsync
kind: api
owners:
- Inno.Scripting.Execution.Contracts
apiSurface: source-clr
sourceFingerprint: 9a41e1c0dc9ee58bdb49ab614718014d7a07b3dc3dc3a4b5954296a5f7243a20
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `channel`:** The authenticated candidate connection.

**Parameter `journal`:** Optional ordered sender state. Keep the scene bytes immutable while retained by this journal.

**Parameter `cancellationToken`:** Cancels candidate preparation.

## Returns

Completion after the candidate has restored the scene set.
