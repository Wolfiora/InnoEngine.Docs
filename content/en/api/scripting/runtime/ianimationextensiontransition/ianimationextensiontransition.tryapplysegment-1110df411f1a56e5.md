---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.1110df411f1a56e566857770d9c396d05914f9006767a9b714a88b03a384baca
symbol: scripting:Inno.Animation:M:InnoEngine.Animation.IAnimationExtensionTransition.TryApplySegment(InnoEngine.Animation.AnimationTarget,InnoEngine.Animation.AnimationExtensionSegment)
title: IAnimationExtensionTransition.TryApplySegment
kind: api
owners:
- Inno.Animation
apiSurface: editor-script
sourceFingerprint: 4cd9c3cc16770058b42b938e820f5d8b6626d6024c68c5f2654c99c046116a78
apiScope: Runtime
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
