---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.3cccfcd0763705ae05b6e005e444e7a0c2b9b4d4fca85ff3632654c80e7805d2
symbol: engine:Inno.Editor.Scene:M:Inno.Editor.Scene.SceneEdits.AccessPlayComponent(System.Guid,System.Func{Inno.Scene.GameComponent,System.Boolean})
title: SceneEdits.AccessPlayComponent
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: 3a3e9a54e1a6a339133b8327dffc5ca98563c08db9a8d77108a500bc69270643
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `id`:** Stable identity in the currently presented Play scene.

**Parameter `change`:** Synchronous owner-thread edit. Return false to reject the change. The caller owns its history entry.

## Returns

The borrowed presentation component for this update, or null outside Play, after removal or on rejection.
