---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.8c131476d285ae9dc0e9a8fcea2dc7a7ba034875b350ca20b02f03f54ef370fb
symbol: engine:Inno.Editor.Scene:M:Inno.Editor.Scene.IEditorPreviewWorlds.Register(Inno.Runtime.RuntimeSession,System.Action)
title: IEditorPreviewWorlds.Register
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: 05ac171f41544ef4bf0e5e29b4da1a52794ef65f35766a4b556c3f639a75a6a6
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `session`:** A live preview session. The query registration does not publish interaction targets.

**Parameter `refresh`:** Refreshes detached presentation data on the owner thread before resolving a query in this domain.

## Returns

A registration that removes the world from scene queries when disposed.

## Exceptions

**Exception `T:System.ArgumentException`:** The session is not a preview.

**Exception `T:System.InvalidOperationException`:** The query module is inactive, the caller is outside its owner thread or the session is already registered.

**Exception `T:System.ObjectDisposedException`:** The session has retired.

## Remarks

Dispose on the owner thread. Stopping the module revokes every registration and releases its refresh callback.
