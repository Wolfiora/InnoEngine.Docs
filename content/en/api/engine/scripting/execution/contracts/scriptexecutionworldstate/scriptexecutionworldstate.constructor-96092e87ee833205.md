---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.96092e87ee83320592e034eb2a22be7da21d51f168237126153c9f62e1c1a585
symbol: engine:Inno.Scripting.Execution.Contracts:M:Inno.Scripting.Execution.ScriptExecutionWorldState.#ctor(System.Int64,System.Int32,System.Boolean,System.Nullable{System.Guid},System.Collections.Generic.IReadOnlyList{System.Guid})
title: ScriptExecutionWorldState.Constructor
kind: api
owners:
- Inno.Scripting.Execution.Contracts
apiSurface: source-clr
sourceFingerprint: d78e6449bfb74ab41ceba715cbc059f2f8464dfa9c78a6e786a039f73d4b7ee8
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
