---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.10425d59f9ecb2870e1bdf2fab434ae95b3d0da50cc0c6947ef186c848424758
symbol: scripting:Inno.Scene:M:InnoEngine.Scene.GameScene.GetComponents``1
title: GameScene.GetComponents
kind: api
owners:
- Inno.Scene
apiSurface: editor-script
sourceFingerprint: 7b582c66cec51404f45f4edf505cb50f170cb38f43ea715f7f4dd6da21b51dcd
apiScope: Runtime
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Type parameters

**Type parameter `TComponent`:** The registered behavior type to query.

## Returns

A read-only snapshot grouped by concrete type. Query again after structural changes.

## Remarks

Read on the scene owner thread. The snapshot does not extend the lifetime of its behaviors.
