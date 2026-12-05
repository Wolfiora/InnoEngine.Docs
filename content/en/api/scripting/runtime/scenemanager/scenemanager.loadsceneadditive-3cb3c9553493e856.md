---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.3cb3c9553493e856584a74404f8c3ea851386155ac77540f3a1b4fc0a8710877
symbol: scripting:Inno.Scene:M:InnoEngine.Scene.SceneManager.LoadSceneAdditive(InnoEngine.Scene.GameScene,System.Boolean,System.Action{InnoEngine.Scene.GameScene})
title: SceneManager.LoadSceneAdditive
kind: api
owners:
- Inno.Scene
apiSurface: editor-script
sourceFingerprint: 6b50b36f84ca0dc9794859a4bd48481461093193fe5fe428f547aab7528574b0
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
