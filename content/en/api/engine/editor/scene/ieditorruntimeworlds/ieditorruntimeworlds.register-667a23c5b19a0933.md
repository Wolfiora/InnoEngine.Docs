---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.667a23c5b19a0933169110229d50d1f1b1677c2a3c9207e4e4bb7e037762dc0f
symbol: engine:Inno.Editor.Scene:M:Inno.Editor.Scene.IEditorRuntimeWorlds.Register(Inno.Runtime.RuntimeSession,System.Action)
title: IEditorRuntimeWorlds.Register
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: 8eabf1293019f00c4d2e61c1931633ec9518faa9748a98c9bedc16e9bfb5ffe4
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `session`:** A live session whose identity domain is registered with the Editor interactions.

**Parameter `refresh`:** Refreshes detached presentation data on the owner thread before resolving a query in this domain.

## Returns

A registration that removes the world from scene queries when disposed.
