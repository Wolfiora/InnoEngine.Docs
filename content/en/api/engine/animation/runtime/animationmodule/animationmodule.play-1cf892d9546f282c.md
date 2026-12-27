---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.1cf892d9546f282c1f24899667d000253cd3796f42e4cb6041dc3ad2d86333f0
symbol: engine:Inno.Animation.Runtime:M:Inno.Animation.Runtime.AnimationModule.Play(Inno.Animation.AnimationAsset,Inno.Animation.AnimationTarget,Inno.Animation.AnimationPlayOptions)
title: AnimationModule.Play
kind: api
owners:
- Inno.Animation.Runtime
apiSurface: source-clr
sourceFingerprint: d328b83ff98545c2bb203a61ea36997d631eebb00a64dc30f729af9392d8abfe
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
