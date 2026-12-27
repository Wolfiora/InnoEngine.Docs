---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.99e5294babc5d5c24efe28284702e0c75f708e69f0e2da90ee951784b3eaef63
symbol: scripting:Inno.Scene:M:InnoEngine.Scene.World.LoadScene(InnoEngine.Scene.GameScene)
title: World.LoadScene
kind: api
owners:
- Inno.Scene
apiSurface: editor-script
sourceFingerprint: fef4217f18543a90272b955688c77a8c7088582054f53466c68ebf0ed3da6739
apiScope: Runtime
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `scene`:** The scene to load.

## Remarks

Candidate activation completes before the current scene set is replaced. An activation failure preserves the old scenes. Once the new set is published, failures retiring old scenes are reported to the caller.
