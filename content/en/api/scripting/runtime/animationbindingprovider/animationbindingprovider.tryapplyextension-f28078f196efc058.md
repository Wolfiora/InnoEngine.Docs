---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.f28078f196efc0585edef32520aa3c8e413d147a5ef3020128ae03c03f5db7ca
symbol: scripting:Inno.Animation:M:InnoEngine.Animation.AnimationBindingProvider.TryApplyExtension(InnoEngine.Animation.AnimationTarget,InnoEngine.Animation.AnimationExtensionSegment)
title: AnimationBindingProvider.TryApplyExtension
kind: api
owners:
- Inno.Animation
apiSurface: editor-script
sourceFingerprint: 30785e821572e92df62654d03722006e1f8d27f21c1256578c984110f6ee6255
apiScope: Runtime
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `target`:** The weak, generation-qualified destination.

**Parameter `segment`:** The current key interval. Treat the authoring keys as read-only and release them before returning.

## Returns

True when applied, or false when the destination or payload is incompatible.
