---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.555310f7cc0511b538fcd1b1cc3ffa47151a1da0ceb0545c2767a34997e73874
symbol: engine:Inno.Animation:M:Inno.Animation.IAnimationService.Play(Inno.Animation.AnimationAsset,Inno.Animation.AnimationTarget,Inno.Animation.AnimationPlayOptions)
title: IAnimationService.Play
kind: api
owners:
- Inno.Animation
apiSurface: source-clr
sourceFingerprint: aba08c5e977a858e821c67ef91eb6824362dc00c8d14072ec6e60f1f359d6760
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
