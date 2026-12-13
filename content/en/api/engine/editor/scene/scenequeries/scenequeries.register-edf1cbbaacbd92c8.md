---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.edf1cbbaacbd92c847866d772234d7c9315b3040478cc6eca1323bcefeb388c7
symbol: engine:Inno.Editor.Scene:M:Inno.Editor.Scene.SceneQueries.Register(Inno.Runtime.RuntimeSession,System.Action)
title: SceneQueries.Register
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: bc21b3644df10e67e84e85866ebaaad968e9d144e178e82f1d8b3d6652fc2612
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
