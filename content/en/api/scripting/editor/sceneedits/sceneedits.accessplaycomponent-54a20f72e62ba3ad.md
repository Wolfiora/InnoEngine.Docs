---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.54a20f72e62ba3adcc65ff1eb678fbb126ae317c81126fea5fd906869c1a7866
symbol: scripting:Inno.Editor.Scene:M:InnoEditor.Scene.SceneEdits.AccessPlayComponent(System.Guid,System.Func{InnoEngine.Scene.GameComponent,System.Boolean})
title: SceneEdits.AccessPlayComponent
kind: api
owners:
- Inno.Editor.Scene
apiSurface: editor-script
sourceFingerprint: c6e7d14896f66becdbeecb69b4cb07124d80e6463eaa5db58a9c2563bcebd0d5
apiScope: Editor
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
