---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.0151c4fb550c4fbf17f0ecf648d8e858f4485c2772905a7d2b18c02e20c33bf7
symbol: engine:Inno.Animation:M:Inno.Animation.AnimationExtensionSegment.TryApply(Inno.Animation.AnimationTarget,System.Func{Inno.Animation.AnimationTarget,Inno.Animation.AnimationExtensionKey,System.Boolean},Inno.Animation.IAnimationExtensionTransition)
title: AnimationExtensionSegment.TryApply
kind: api
owners:
- Inno.Animation
apiSurface: source-clr
sourceFingerprint: 5f229e8092e902f536ce0d54dc7cd338e553b62044683c23d85d4b7d73719d48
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
