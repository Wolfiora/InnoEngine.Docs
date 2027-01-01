---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.132cab008edb30757521c629749125788560de330df318d8e06f131d8d6ea024
symbol: engine:Inno.Editor.Scene:M:Inno.Editor.Scene.SceneEdits.AddSystemAsync(Inno.Editor.Scene.SceneObjectSnapshot,Inno.Extensibility.Types.TypeRef,System.Threading.CancellationToken)
title: SceneEdits.AddSystemAsync
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: 8e40dc34764398f9616eaacc263eb7ac234a11221e43140eb03f5791dc2a6c7a
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `scene`:** The scene snapshot returned by SceneQueries.

**Parameter `type`:** The stable identity of the system type.

**Parameter `cancellationToken`:** Cancels before the owner admits the edit.

## Returns

The edit outcome and the exact new system reference on success.
