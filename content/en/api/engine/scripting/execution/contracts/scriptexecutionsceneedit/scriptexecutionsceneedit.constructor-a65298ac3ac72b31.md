---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.a65298ac3ac72b31ca6b2403be0c9b807e3a2808e018e23ecec18cd36cac90c7
symbol: engine:Inno.Scripting.Execution.Contracts:M:Inno.Scripting.Execution.ScriptExecutionSceneEdit.#ctor(System.Guid,System.Int64,Inno.Scripting.Execution.ScriptExecutionSceneEditOperation,System.Collections.Immutable.ImmutableArray{Inno.Scripting.Execution.ScriptExecutionSceneTarget},System.Collections.Immutable.ImmutableArray{Inno.Scripting.Execution.ScriptExecutionSceneRevision},System.Nullable{Inno.Scripting.Execution.ScriptExecutionSceneTarget},System.Nullable{Inno.Scripting.Execution.ScriptExecutionSceneTarget},System.Nullable{System.Int32},System.Collections.Immutable.ImmutableArray{Inno.Scripting.Execution.ScriptExecutionScenePlacementChange},System.Collections.Immutable.ImmutableArray{Inno.Scripting.Execution.ScriptExecutionScenePropertyEdit},Inno.Scripting.Execution.ScriptExecutionAnimationParameterChange,System.Nullable{Inno.Scripting.Execution.ScriptExecutionSceneEnabledChange},System.Boolean,Inno.Scripting.Execution.ScriptExecutionSubtree,System.Collections.Immutable.ImmutableArray{Inno.Scripting.Execution.ScriptExecutionScenePlacement},System.Collections.Immutable.ImmutableArray{Inno.Scripting.Execution.ScriptExecutionScenePlacement},Inno.Scripting.Execution.ScriptExecutionSceneElementEdit,System.Collections.Immutable.ImmutableArray{Inno.Scripting.Execution.ScriptExecutionSceneMetadataEdit},System.Nullable{Inno.Scripting.Execution.ScriptExecutionSceneObjectCreation})
title: ScriptExecutionSceneEdit.Constructor
kind: api
owners:
- Inno.Scripting.Execution.Contracts
apiSurface: source-clr
sourceFingerprint: 2c50a5d35bb8aeb6643c208c2edf4c43851d592efa95cbb43c948aa51959f454
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `requestID`:** The immutable identity also used to request the resulting receipt.

**Parameter `sequence`:** A positive, strictly increasing edit number in this generation, or zero for lookup by request identity.

**Parameter `operation`:** The operation to apply.

**Parameter `targets`:** The ordered targets, or an empty array for receipt lookup.

**Parameter `revisions`:** The scene revisions needed by the operation.

**Parameter `destination`:** The addressed scene for placement or structural changes, otherwise null.

**Parameter `parent`:** The addressed parent, or null for scene roots.

**Parameter `index`:** The final sibling index for a move. Null means append where supported.

**Parameter `placements`:** The exact roots and their expected and replacement placements.

**Parameter `properties`:** The exact property replacements for a serialized assignment.

**Parameter `animationParameter`:** The input change for an exact animation playback.

**Parameter `enabled`:** The activation change for an exact scene member.

**Parameter `requireExactProperties`:** Whether a property replay must restore the recorded results without normalization.

**Parameter `subtree`:** The persistent subtree data required for exact structural replay.

**Parameter `subtreePlacements`:** The final placement of each duplicate or restored root, or the expected placement for removal.

**Parameter `sourcePlacements`:** The expected placement of each source root when duplicating a selection.

**Parameter `element`:** An element edit; targets contain the owner first, then the removed member if applicable.

**Parameter `metadata`:** The bounded set of exact scene or object metadata replacements.

**Parameter `creation`:** The initial state of a newly created GameObject, or null for the defaults.
