---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.0ee3a00e6fc0e5907dc9a323e85ee3c07d35a13c9c5f4cc003def21164528b84
symbol: scripting:Inno.Animation:M:InnoEngine.Animation.AnimationExtensionSegment.TryApply(InnoEngine.Animation.AnimationTarget,System.Func{InnoEngine.Animation.AnimationTarget,InnoEngine.Animation.AnimationExtensionKey,System.Boolean},InnoEngine.Animation.IAnimationExtensionTransition)
title: AnimationExtensionSegment.TryApply
kind: api
owners:
- Inno.Animation
apiSurface: editor-script
sourceFingerprint: b050703503bfb055edad8151dec8337f74f9e30f6541210fee6f3e30383044b3
apiScope: Runtime
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `target`:** The target passed to either provider operation.

**Parameter `applyKey`:** The discrete key operation. An active key with a null payload represents an explicit clear.

**Parameter `transition`:** The optional provider that implements custom transitions.

## Returns

Whether either operation applied a value. Neither operation is called before the first key.
