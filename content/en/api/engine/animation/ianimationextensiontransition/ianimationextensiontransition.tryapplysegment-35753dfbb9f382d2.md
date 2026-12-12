---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.35753dfbb9f382d214db02284419f6c610b924051a60d45a30fe2d0187cfc502
symbol: engine:Inno.Animation:M:Inno.Animation.IAnimationExtensionTransition.TryApplySegment(Inno.Animation.AnimationTarget,Inno.Animation.AnimationExtensionSegment)
title: IAnimationExtensionTransition.TryApplySegment
kind: api
owners:
- Inno.Animation
apiSurface: source-clr
sourceFingerprint: ec5f6a1cdc9ec22f4be70ed0389469266701e487a582021f9ffabbbd2847a4c6
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `target`:** The target the provider resolves and updates.

**Parameter `segment`:** The adjacent keys, provider-defined transition ID and progress sampled from the authored curve.

## Returns

True if the provider applied the transition. Return false without changing the target if the transition is unsupported.
