---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.e6c24b56e74aab509f30141bc1122af4416f18e4f16c92344c3587404fcf22ab
symbol: engine:Inno.Editor.Scene:M:Inno.Editor.Scene.EditorSceneWorkspaceFactory.Create(Inno.Runtime.RuntimeSession,Inno.Assets.Pipeline.AssetPipeline,Inno.Core.Settings.IProjectSettingsLookup,Inno.Extensibility.Types.TypeCatalog,Inno.Core.Serialization.SerializationRegistry,Inno.Core.Logging.LogRouter,Inno.Editor.Interactions.IEditorSelectionCoordinator)
title: EditorSceneWorkspaceFactory.Create
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: 7e88f68bd974e875bf819a94fbe81bd19e3df3ab1a28b6398e19f9df51936c3b
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `runtimeSession`:** The Edit session that owns the workspace scene world.

**Parameter `assets`:** The authoring asset pipeline used for scene and prefab documents.

**Parameter `settings`:** The read-only effective project settings whose current project identity scopes discovered asset identities.

**Parameter `types`:** The host type catalog used for scene extension generations.

**Parameter `serialization`:** The host serialization registry used for scene snapshots.

**Parameter `logs`:** The application log router used for workspace lifecycle diagnostics.

**Parameter `selection`:** The optional selection coordinator used by the standalone document workspace.

## Returns

A host that owns both the document and Play Mode interfaces of the workspace.

## Exceptions

**Exception `T:System.ArgumentNullException`:** Thrown when a required owner is `null`.
