---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.efc42abec9d5fd6f971bfb6b0b2853b9ee8ee678c80620fdd62c7dfb644afe64
symbol: engine:Inno.Scripting.Execution.Contracts:T:Inno.Scripting.Execution.ScriptExecutionWorldState
title: ScriptExecutionWorldState
kind: api
owners:
- Inno.Scripting.Execution.Contracts
apiSurface: source-clr
sourceFingerprint: b2d6f301d83b989106dc59c12d9fca0071eece8574e53c321fdc2807e8162776
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `frameCount`:** The number of simulation frames completed, including frames continued from a checkpoint.

**Parameter `randomSeed`:** The seed of the world's current random stream.

**Parameter `isPaused`:** Whether the execution clock is stopped or the runtime has paused scaled simulation.

**Parameter `activeSceneID`:** The persistent identity of the active scene, if there is one.

**Parameter `sceneIDs`:** The persistent identities of all loaded scenes in load order.
