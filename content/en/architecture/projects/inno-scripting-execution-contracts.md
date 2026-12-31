---
# Generated metadata. Maintained by project synchronization tooling.
uid: project.inno-scripting-execution-contracts
symbol: project:Inno.Scripting.Execution.Contracts
title: Inno.Scripting.Execution.Contracts
kind: project
owners:
- Inno.Scripting.Execution.Contracts
sourceFingerprint: f8be3dc0b70110837fe92870a93024381ef1f2b52bc5bd9a0cc9d8cff2a5c73a
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

# Inno.Scripting.Execution.Contracts

## Source contracts

### Inno.Scripting.Execution.ScriptExecutionAnimationParameterChange (engine)

Changes one input of an exact animation playback without replacing its clocks or state.

### Inno.Scripting.Execution.ScriptExecutionChannel (engine)

Exchanges bounded, length-prefixed frames over a private duplex connection. The connection owner must close both streams if a frame operation fails.

### Inno.Scripting.Execution.ScriptExecutionControl (engine)

Exchanges ordered Play barriers on one authenticated worker connection. Each peer owns a separate instance.

### Inno.Scripting.Execution.ScriptExecutionDocument (engine)

Describes one read-only document view in a published preview generation.

### Inno.Scripting.Execution.ScriptExecutionFrame (engine)

Exchanges frame and preparation commands over an authenticated execution channel.

### Inno.Scripting.Execution.ScriptExecutionGeneration (engine)

Identifies the artifact closure prepared by the authenticated candidate.

### Inno.Scripting.Execution.ScriptExecutionHandshake (engine)

Authenticates the first exchange on a private execution connection against a launch secret and verifies that both peers use the same product and contract build.

### Inno.Scripting.Execution.ScriptExecutionHierarchy (engine)

One immutable baseline captured inside the main Play world.

### Inno.Scripting.Execution.ScriptExecutionHierarchyMember (engine)

One component or system described without retaining its live instance or CLR type.

### Inno.Scripting.Execution.ScriptExecutionHierarchyObject (engine)

One linked GameObject in a worker's hierarchy snapshot.

### Inno.Scripting.Execution.ScriptExecutionHierarchyScene (engine)

One published scene and the ordered collection of its hierarchy objects.

### Inno.Scripting.Execution.ScriptExecutionIdentity (engine)

Identifies one execution generation for the lifetime of its owning project session.

### Inno.Scripting.Execution.ScriptExecutionInspection (engine)

Detached Inspector data for one exact target in a published worker.

### Inno.Scripting.Execution.ScriptExecutionModule (engine)

Describes a module in an immutable execution generation.

### Inno.Scripting.Execution.ScriptExecutionModuleInfo (engine)

Detached description of one module or service without live type or instance references.

### Inno.Scripting.Execution.ScriptExecutionOperation (engine)

Identifies a simulation operation on the published Play world.

### Inno.Scripting.Execution.ScriptExecutionPage (engine)

Identifies a bounded, on-demand inspection of a worker world.

### Inno.Scripting.Execution.ScriptExecutionPreviewStart (engine)

Carries one detached preview scene and its optional generation-local initialization request.

### Inno.Scripting.Execution.ScriptExecutionProperty (engine)

One captured property without an owner, accessor or CLR type.

### Inno.Scripting.Execution.ScriptExecutionPropertyChange (engine)

A bounded JSON property replacement, interpreted against an exact target and declaration.

### Inno.Scripting.Execution.ScriptExecutionPropertyContract (engine)

A structural Editor value contract without CLR or serializer state.

### Inno.Scripting.Execution.ScriptExecutionPropertyMember (engine)

A wire description of a serialized object's member.

### Inno.Scripting.Execution.ScriptExecutionReceipt (engine)

Reports an acknowledged Play barrier without copying a rendered image.

### Inno.Scripting.Execution.ScriptExecutionRenderedFrame (engine)

Carries a detached game image from a single admitted execution generation.

### Inno.Scripting.Execution.ScriptExecutionSceneEdit (engine)

Describes one scene mutation or result lookup. Generation admission is part of the enclosing execution message.

### Inno.Scripting.Execution.ScriptExecutionSceneEditOperation (engine)

Identifies a typed operation submitted on the scene edit channel.

### Inno.Scripting.Execution.ScriptExecutionSceneEditReceipt (engine)

The result from the addressed scene owner, with detached values for presentation and history.

### Inno.Scripting.Execution.ScriptExecutionSceneEditState (engine)

Describes the authoritative disposition of a Scene edit.

### Inno.Scripting.Execution.ScriptExecutionSceneElementChange (engine)

An applied element edit and the data required to reverse it.

### Inno.Scripting.Execution.ScriptExecutionSceneElementEdit (engine)

A typed request to add, remove or restore a component or system.

### Inno.Scripting.Execution.ScriptExecutionSceneElementKind (engine)

Identifies the collection addressed by a scene element edit.

### Inno.Scripting.Execution.ScriptExecutionSceneElementReplay (engine)

Detached state for replay in the worker generation that issued it.

### Inno.Scripting.Execution.ScriptExecutionSceneEnabledChange (engine)

Captures an activation flag before and after a requested edit.

### Inno.Scripting.Execution.ScriptExecutionSceneHit (engine)

Captures one hit and its optional frame-local translation handle.

### Inno.Scripting.Execution.ScriptExecutionSceneJournal (engine)

Tracks one immutable checkpoint for an ordered, single-direction stream on one worker connection. Keep separate journals for capture and candidate restoration. Drop the journal with its stream.

### Inno.Scripting.Execution.ScriptExecutionSceneMetadataChange (engine)

The expected and replacement values of the addressed built-in metadata fields.

### Inno.Scripting.Execution.ScriptExecutionSceneMetadataEdit (engine)

One replacement of an exact target's built-in metadata.

### Inno.Scripting.Execution.ScriptExecutionSceneNavigation (engine)

Carries a Scene camera gesture separately from the input consumed by the Play world.

### Inno.Scripting.Execution.ScriptExecutionSceneObjectCreation (engine)

Initial built-in values for a GameObject created by its scene owner.

### Inno.Scripting.Execution.ScriptExecutionScenePick (engine)

Addresses a Scene image on the exact worker connection that published it.

### Inno.Scripting.Execution.ScriptExecutionScenePlacement (engine)

An exact placement within the addressed generation.

### Inno.Scripting.Execution.ScriptExecutionScenePlacementChange (engine)

The previous and resulting placement of one moved root.

### Inno.Scripting.Execution.ScriptExecutionScenePropertyEdit (engine)

A property replacement bound to its exact owner in the addressed generation.

### Inno.Scripting.Execution.ScriptExecutionSceneRevision (engine)

Requires a scene to retain its observed revisions until the edit takes effect.

### Inno.Scripting.Execution.ScriptExecutionSceneSet (engine)

Transfers an ordered, detached runtime scene set between execution owners.

### Inno.Scripting.Execution.ScriptExecutionSceneTarget (engine)

A transient edit target interpreted only by the main world of the addressed worker generation.

### Inno.Scripting.Execution.ScriptExecutionSubtree (engine)

Persistent data for exact replay of a bounded selection of subtrees.

### Inno.Scripting.Execution.ScriptExecutionSubtreeChange (engine)

Inserted or removed subtrees and their authoritative placements.

### Inno.Scripting.Execution.ScriptExecutionTextInput (engine)

Describes the active text control at the end of a worker frame in logical viewport coordinates.

### Inno.Scripting.Execution.ScriptExecutionViewports (engine)

Describes the two independent outputs of a single interactive Play world.

### Inno.Scripting.Execution.ScriptExecutionWorldCommand (engine)

Identifies an operation addressed to an execution worker's scene world.

### Inno.Scripting.Execution.ScriptExecutionWorldState (engine)

Describes the published worker's world at a simulation frame boundary.

