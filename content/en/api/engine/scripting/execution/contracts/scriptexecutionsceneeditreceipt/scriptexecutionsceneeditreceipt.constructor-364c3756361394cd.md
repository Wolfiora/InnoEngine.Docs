---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.364c3756361394cd3813857755652b425bb23d208d41c27bac33c3ddf0f09817
symbol: engine:Inno.Scripting.Execution.Contracts:M:Inno.Scripting.Execution.ScriptExecutionSceneEditReceipt.#ctor(System.Guid,Inno.Scripting.Execution.ScriptExecutionSceneEditState,System.Collections.Immutable.ImmutableArray{Inno.Scripting.Execution.ScriptExecutionScenePlacementChange},System.Collections.Immutable.ImmutableArray{Inno.Scripting.Execution.ScriptExecutionScenePropertyEdit},Inno.Scripting.Execution.ScriptExecutionAnimationParameterChange,System.Nullable{Inno.Scripting.Execution.ScriptExecutionSceneEnabledChange},Inno.Scripting.Execution.ScriptExecutionSubtreeChange,Inno.Scripting.Execution.ScriptExecutionSceneElementChange,System.Collections.Immutable.ImmutableArray{Inno.Scripting.Execution.ScriptExecutionSceneMetadataEdit})
title: ScriptExecutionSceneEditReceipt.Constructor
kind: api
owners:
- Inno.Scripting.Execution.Contracts
apiSurface: source-clr
sourceFingerprint: d396bc131d4b4c44c155352c624b313197843381208a48e5cac281d291f00641
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `requestID`:** The request whose outcome this describes.

**Parameter `state`:** The authoritative disposition.

**Parameter `placements`:** The roots whose placements changed.

**Parameter `properties`:** The exact property owners, keys, and actual before and after values for history.

**Parameter `animationParameter`:** The exact animation parameter and actual before and after values for history.

**Parameter `enabled`:** The actual before and after activation flags for history.

**Parameter `subtreeChange`:** The exact registration and persistent data of an inserted or removed subtree.

**Parameter `elementChange`:** The exact registration and persistent data of an inserted or removed scene element.

**Parameter `metadata`:** The exact scenes or objects and actual metadata changes for history.
