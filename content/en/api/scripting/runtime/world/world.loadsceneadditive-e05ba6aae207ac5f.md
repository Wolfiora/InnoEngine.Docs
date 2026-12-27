---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.e05ba6aae207ac5f5b371bbecfe47fb7f6d1f0704a1c4f19b7a6978da5474072
symbol: scripting:Inno.Scene:M:InnoEngine.Scene.World.LoadSceneAdditive(InnoEngine.Scene.GameScene,System.Boolean,System.Action{InnoEngine.Scene.GameScene})
title: World.LoadSceneAdditive
kind: api
owners:
- Inno.Scene
apiSurface: editor-script
sourceFingerprint: c7e3d9a76a6f7f5219727d63eba2b37c85569ff706873cee808fa8edb4f6e90f
apiScope: Runtime
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `scene`:** The scene to load additively.

**Parameter `makeActive`:** Whether the loaded scene becomes active.

**Parameter `initialize`:** Optional owner-thread initialization of the unloaded candidate before activation callbacks. Mutate only the candidate; failure destroys it without replacing previously loaded scenes.
