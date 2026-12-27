---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.7e39d2336c3eea99fa2ca35a1d3e0e367553e2434b452470d28d563e8c463784
symbol: engine:Inno.Scripting.Execution.Contracts:M:Inno.Scripting.Execution.ScriptExecutionSubtreeChange.#ctor(System.Collections.Immutable.ImmutableArray{Inno.Scripting.Execution.ScriptExecutionSceneTarget},System.Collections.Immutable.ImmutableArray{Inno.Scripting.Execution.ScriptExecutionScenePlacement},Inno.Scripting.Execution.ScriptExecutionSubtree,System.Boolean)
title: ScriptExecutionSubtreeChange.Constructor
kind: api
owners:
- Inno.Scripting.Execution.Contracts
apiSurface: source-clr
sourceFingerprint: 100a1a17f1663a358e9da400f3cd2960f501fbbee8ac90269e73f789d114f626
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `targets`:** The exact root registrations created or removed by the edit.

**Parameter `placements`:** The roots' placements on the side of the edit where they exist.

**Parameter `subtree`:** The persistent data required to restore or compare the selection.

**Parameter `existsAfter`:** Whether the edit left the roots present.
