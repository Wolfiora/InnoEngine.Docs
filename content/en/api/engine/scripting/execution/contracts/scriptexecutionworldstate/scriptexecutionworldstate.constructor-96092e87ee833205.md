---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.96092e87ee83320592e034eb2a22be7da21d51f168237126153c9f62e1c1a585
symbol: engine:Inno.Scripting.Execution.Contracts:M:Inno.Scripting.Execution.ScriptExecutionWorldState.#ctor(System.Int64,System.Int32,System.Boolean,System.Nullable{System.Guid},System.Collections.Generic.IReadOnlyList{System.Guid})
title: ScriptExecutionWorldState.Constructor
kind: api
owners:
- Inno.Scripting.Execution.Contracts
apiSurface: source-clr
sourceFingerprint: e02ff20f5028c68d8bea5f6db875530bd0c36de8f3221f9f49a275917429a84b
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `frameCount`:** The number of simulation frames completed, including frames continued from a checkpoint.

**Parameter `randomSeed`:** The seed of the world's current random stream.

**Parameter `isPaused`:** Whether the runtime clock has paused scaled simulation.

**Parameter `activeSceneID`:** The persistent identity of the active scene, if there is one.

**Parameter `sceneIDs`:** The persistent identities of all loaded scenes in load order.
