---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.e0dee5d6284341d0ece6cb60e0e9d27bcfa89d1368fbd91258cece48fffd5cd8
symbol: engine:Inno.Editor.Scene:M:Inno.Editor.Scene.SceneEdits.AddComponentAsync(Inno.Editor.Scene.SceneObjectSnapshot,Inno.Extensibility.Types.TypeRef,System.Threading.CancellationToken)
title: SceneEdits.AddComponentAsync
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: be65c13fe8910ee0f38232b2c4d2839b806d1d19ab7729ce133738256fb97174
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `owner`:** The object snapshot returned by SceneQueries.

**Parameter `type`:** The stable identity of the component type.

**Parameter `cancellationToken`:** Cancels before the owner admits the edit.

## Returns

The edit outcome and the exact new component reference on success.
