---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.45c18979f306d7a93014fd5986012d8429ba0fbba279f14ac1636fbbe3093594
symbol: scripting:Inno.Animation:M:InnoEngine.Animation.Animation.Play(InnoEngine.Animation.AnimationAsset,InnoEngine.Animation.AnimationTarget,InnoEngine.Animation.AnimationPlayOptions)
title: Animation.Play
kind: api
owners:
- Inno.Animation
apiSurface: editor-script
sourceFingerprint: f9d4d0cbc986a6ea001c2908b6e516a0991e1894abaedc95630ffe94fc958a11
apiScope: Runtime
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `controller`:** The validated controller definition, captured when playback starts.

**Parameter `target`:** The weak destination or explicit sampling-only policy.

**Parameter `options`:** Session clock, speed, weight and layer. Individual motions own their looping rules.

## Returns

A generation-checked handle owned by this session.

## Exceptions

**Exception `T:System.ArgumentNullException`:** The controller definition is null.

**Exception `T:System.ArgumentException`:** The target or playback options are invalid.

**Exception `T:System.InvalidOperationException`:** The definition is missing or invalid, or no playback slot is available.
