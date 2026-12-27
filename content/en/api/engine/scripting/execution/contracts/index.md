---
uid: api.directory.engine.scripting.execution.contracts
title: "Contracts"
kind: landing
owners: []
---

# Contracts

Find types in this project category. Each type links to its exact declarations and member contracts.

## Types

| Type | Purpose |
| --- | --- |
| [ScriptExecutionAnimationParameterChange](scriptexecutionanimationparameterchange/index.md) | Changes one input of an exact animation playback without replacing its clocks or state. |
| [ScriptExecutionChannel](scriptexecutionchannel/index.md) | Exchanges bounded, length-prefixed frames over a private duplex connection. The connection owner must close both streams if a frame operation fails. |
| [ScriptExecutionControl](scriptexecutioncontrol/index.md) | Exchanges ordered Play barriers on one authenticated worker connection. Each peer owns a separate instance. |
| [ScriptExecutionDocument](scriptexecutiondocument/index.md) | Describes one read-only document view in a published preview generation. |
| [ScriptExecutionFrame](scriptexecutionframe/index.md) | Exchanges frame and preparation commands over an authenticated execution channel. |
| [ScriptExecutionGeneration](scriptexecutiongeneration/index.md) | Identifies the artifact closure prepared by the authenticated candidate. |
| [ScriptExecutionHandshake](scriptexecutionhandshake/index.md) | Authenticates the first exchange on a private execution connection against a launch secret and verifies that both peers use the same product and contract build. |
| [ScriptExecutionHierarchy](scriptexecutionhierarchy/index.md) | One immutable baseline captured inside the main Play world. |
| [ScriptExecutionHierarchyMember](scriptexecutionhierarchymember/index.md) | One component or system described without retaining its live instance or CLR type. |
| [ScriptExecutionHierarchyObject](scriptexecutionhierarchyobject/index.md) | One linked GameObject in a worker&#39;s hierarchy snapshot. |
| [ScriptExecutionHierarchyScene](scriptexecutionhierarchyscene/index.md) | One published scene and the ordered collection of its hierarchy objects. |
| [ScriptExecutionIdentity](scriptexecutionidentity/index.md) | Identifies one execution generation for the lifetime of its owning project session. |
| [ScriptExecutionInspection](scriptexecutioninspection/index.md) | Detached Inspector data for one exact target in a published worker. |
| [ScriptExecutionModule](scriptexecutionmodule/index.md) | Describes a module in an immutable execution generation. |
| [ScriptExecutionModuleInfo](scriptexecutionmoduleinfo/index.md) | Detached description of one module or service without live type or instance references. |
| [ScriptExecutionOperation](scriptexecutionoperation/index.md) | Identifies a simulation operation on the published Play world. |
| [ScriptExecutionPage](scriptexecutionpage/index.md) | Identifies a bounded, on-demand inspection of a worker world. |
| [ScriptExecutionPreviewStart](scriptexecutionpreviewstart/index.md) | Carries one detached preview scene and its optional generation-local initialization request. |
| [ScriptExecutionProperty](scriptexecutionproperty/index.md) | One captured property without an owner, accessor or CLR type. |
| [ScriptExecutionPropertyChange](scriptexecutionpropertychange/index.md) | A bounded JSON property replacement, interpreted against an exact target and declaration. |
| [ScriptExecutionPropertyContract](scriptexecutionpropertycontract/index.md) | A structural Editor value contract without CLR or serializer state. |
| [ScriptExecutionPropertyMember](scriptexecutionpropertymember/index.md) | A wire description of a serialized object&#39;s member. |
| [ScriptExecutionReceipt](scriptexecutionreceipt/index.md) | Reports an acknowledged Play barrier without copying a rendered image. |
| [ScriptExecutionRenderedFrame](scriptexecutionrenderedframe/index.md) | Carries a detached game image from a single admitted execution generation. |
| [ScriptExecutionSceneEdit](scriptexecutionsceneedit/index.md) | Describes one scene mutation or result lookup. Generation admission is part of the enclosing execution message. |
| [ScriptExecutionSceneEditOperation](scriptexecutionsceneeditoperation/index.md) | Identifies a typed operation submitted on the scene edit channel. |
| [ScriptExecutionSceneEditReceipt](scriptexecutionsceneeditreceipt/index.md) | The result from the addressed scene owner, with detached values for presentation and history. |
| [ScriptExecutionSceneEditState](scriptexecutionsceneeditstate/index.md) | Describes the authoritative disposition of a Scene edit. |
| [ScriptExecutionSceneElementChange](scriptexecutionsceneelementchange/index.md) | An applied element edit and the data required to reverse it. |
| [ScriptExecutionSceneElementEdit](scriptexecutionsceneelementedit/index.md) | A typed request to add, remove or restore a component or system. |
| [ScriptExecutionSceneElementKind](scriptexecutionsceneelementkind/index.md) | Identifies the collection addressed by a scene element edit. |
| [ScriptExecutionSceneElementReplay](scriptexecutionsceneelementreplay/index.md) | Detached state for replay in the worker generation that issued it. |
| [ScriptExecutionSceneEnabledChange](scriptexecutionsceneenabledchange/index.md) | Captures an activation flag before and after a requested edit. |
| [ScriptExecutionSceneHit](scriptexecutionscenehit/index.md) | Captures one hit and its optional frame-local translation handle. |
| [ScriptExecutionSceneJournal](scriptexecutionscenejournal/index.md) | Tracks one immutable checkpoint for an ordered, single-direction stream on one worker connection. Keep separate journals for capture and candidate restoration. Drop the journal with its stream. |
| [ScriptExecutionSceneMetadataChange](scriptexecutionscenemetadatachange/index.md) | The expected and replacement values of the addressed built-in metadata fields. |
| [ScriptExecutionSceneMetadataEdit](scriptexecutionscenemetadataedit/index.md) | One replacement of an exact target&#39;s built-in metadata. |
| [ScriptExecutionSceneNavigation](scriptexecutionscenenavigation/index.md) | Carries a Scene camera gesture separately from the input consumed by the Play world. |
| [ScriptExecutionSceneObjectCreation](scriptexecutionsceneobjectcreation/index.md) | Initial built-in values for a GameObject created by its scene owner. |
| [ScriptExecutionScenePick](scriptexecutionscenepick/index.md) | Addresses a Scene image on the exact worker connection that published it. |
| [ScriptExecutionScenePlacement](scriptexecutionsceneplacement/index.md) | An exact placement within the addressed generation. |
| [ScriptExecutionScenePlacementChange](scriptexecutionsceneplacementchange/index.md) | The previous and resulting placement of one moved root. |
| [ScriptExecutionScenePropertyEdit](scriptexecutionscenepropertyedit/index.md) | A property replacement bound to its exact owner in the addressed generation. |
| [ScriptExecutionSceneRevision](scriptexecutionscenerevision/index.md) | Requires a scene to retain its observed revisions until the edit takes effect. |
| [ScriptExecutionSceneSet](scriptexecutionsceneset/index.md) | Transfers an ordered, detached runtime scene set between execution owners. |
| [ScriptExecutionSceneTarget](scriptexecutionscenetarget/index.md) | A transient edit target interpreted only by the main world of the addressed worker generation. |
| [ScriptExecutionSubtree](scriptexecutionsubtree/index.md) | Persistent data for exact replay of a bounded selection of subtrees. |
| [ScriptExecutionSubtreeChange](scriptexecutionsubtreechange/index.md) | Inserted or removed subtrees and their authoritative placements. |
| [ScriptExecutionTextInput](scriptexecutiontextinput/index.md) | Describes the active text control at the end of a worker frame in logical viewport coordinates. |
| [ScriptExecutionViewports](scriptexecutionviewports/index.md) | Describes the two independent outputs of a single interactive Play world. |
| [ScriptExecutionWorldCommand](scriptexecutionworldcommand/index.md) | Identifies an operation addressed to an execution worker&#39;s scene world. |
| [ScriptExecutionWorldState](scriptexecutionworldstate/index.md) | Describes the published worker&#39;s world at a simulation frame boundary. |

