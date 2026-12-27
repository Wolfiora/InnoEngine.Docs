---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.fc1ec881c3c59cc08fca9342daaa5e86b9e8af87abc164a4c369514aaa0631bb
symbol: engine:Inno.Animation:M:Inno.Animation.AnimationBindingProvider.TryApplyExtension(Inno.Animation.AnimationTarget,Inno.Animation.AnimationExtensionSegment)
title: AnimationBindingProvider.TryApplyExtension
kind: api
owners:
- Inno.Animation
apiSurface: source-clr
sourceFingerprint: 7399814ad8fe27dc85eeb108a602988d21363e41abad0a8f2260f415ba966278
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
