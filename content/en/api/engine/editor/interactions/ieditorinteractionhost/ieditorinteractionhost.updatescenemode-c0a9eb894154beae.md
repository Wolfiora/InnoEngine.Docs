---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.c0a9eb894154beaed892ff4bc0c661ef3f2e891185d51fa6cd9e73e84e79ddf0
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.IEditorInteractionHost.UpdateSceneMode(Inno.Editor.Interactions.EditorSceneViewportSession,System.Nullable{System.Guid},System.Func{System.Type,System.Boolean})
title: IEditorInteractionHost.UpdateSceneMode
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 28bc559d014a11bafd8974c038e10d5e7134343cf0479c9eb2504ec8a0601fbc
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `viewport`:** The viewport using this interaction host.

**Parameter `activeSceneID`:** The active scene's persistent identity, or null if there is no active scene.

**Parameter `containsComponent`:** A synchronous query of whether the active scene contains a component assignable to a type.

## Returns

The active mode ID, or null when no eligible mode is installed.
