---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.e26232563fb0c17fa1fdaa2d6b7801d79752bfe61d12fdff34750401caae49bb
symbol: engine:Inno.Scene:M:Inno.Scene.GameScene.GetComponents``1
title: GameScene.GetComponents
kind: api
owners:
- Inno.Scene
apiSurface: source-clr
sourceFingerprint: 14a87c399dc67dc2a629a3ffb4483af28411095c05781b85ac76f1a955421317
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
