---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.0b86f12ece178630b3070c4563b904465227e057bb24d77b1fbd79d49a442a4f
symbol: engine:Inno.Scene:M:Inno.Scene.GameScene.AttachSerializedComponent(Inno.Scene.GameObject,Inno.Extensibility.Types.TypeRef,System.String,System.ReadOnlySpan{System.Byte})
title: GameScene.AttachSerializedComponent
kind: api
owners:
- Inno.Scene
apiSurface: source-clr
sourceFingerprint: 92fd34ac8268f7eefe541eb07389a2ffdb94f3f8bbedb9040e5e4e41eed4dec7
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `owner`:** The object in this scene receiving the component.

**Parameter `type`:** Stable component identity from the published declaration.

**Parameter `name`:** Qualified type name retained if the declaration disappears.

**Parameter `properties`:** Serialized default properties from the authoring worker.

## Returns

The document representation, which preserves properties without running project code.
