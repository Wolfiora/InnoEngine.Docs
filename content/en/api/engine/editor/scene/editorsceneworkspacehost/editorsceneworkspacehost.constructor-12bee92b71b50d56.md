---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.12bee92b71b50d566bbbbe71452ae51d5097416e5bce4f10857fc6f9cf4558a6
symbol: engine:Inno.Editor.Scene:M:Inno.Editor.Scene.EditorSceneWorkspaceHost.#ctor(Inno.Runtime.RuntimeSession,Inno.Assets.Pipeline.AssetPipeline,Inno.Core.Settings.IProjectSettingsLookup,Inno.Extensibility.Types.TypeCatalog,Inno.Core.Serialization.SerializationRegistry,Inno.Core.Logging.LogRouter,Inno.Editor.Interactions.IEditorSelectionCoordinator)
title: EditorSceneWorkspaceHost.Constructor
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: da71a8beb5caaa646f990c985a37c08666fdb5828721a2df57ed3c0ce960a239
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

## Exceptions

**Exception `T:System.ArgumentNullException`:** Thrown when a required owner is `null`.
