---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.ba06a3d0013398ed337bdb9f6191c157bd4f897bb79fd934bfb533af3accf345
symbol: engine:Inno.Scripting.Execution.Contracts:T:Inno.Scripting.Execution.ScriptExecutionSceneEdit
title: ScriptExecutionSceneEdit
kind: api
owners:
- Inno.Scripting.Execution.Contracts
apiSurface: source-clr
sourceFingerprint: 239b7b36d493ffbfa8a2b08b8dae93bfdc0fea4acee2962b01ddf647f6cf0865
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
