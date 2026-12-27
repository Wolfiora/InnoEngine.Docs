---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.f9a192842a14c81538145e2a4999f2f024890a4968ee3f4937e1995fcc4c5c4d
symbol: engine:Inno.Animation:M:Inno.Animation.IAnimationService.Play(Inno.Animation.AnimationAsset,Inno.Animation.AnimationTarget)
title: IAnimationService.Play
kind: api
owners:
- Inno.Animation
apiSurface: source-clr
sourceFingerprint: c708406e4d9757248b588bbc83baa2098432b07b32ae2bf67b66316e7543366a
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `controller`:** The validated controller definition, captured when playback starts.

**Parameter `target`:** The weak destination or explicit sampling-only policy.

## Returns

A generation-checked handle owned by this session.

## Exceptions

**Exception `T:System.ArgumentNullException`:** The controller definition is null.

**Exception `T:System.ArgumentException`:** The target or playback options are invalid.

**Exception `T:System.InvalidOperationException`:** The definition is missing or invalid, or no playback slot is available.
