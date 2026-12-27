---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.e06db462bedbe4e0e4172592f53a62675a29744315050705041e0d3f4d22c997
symbol: engine:Inno.Animation.Runtime:M:Inno.Animation.Runtime.AnimationModule.Play(Inno.Animation.AnimationAsset,Inno.Animation.AnimationTarget)
title: AnimationModule.Play
kind: api
owners:
- Inno.Animation.Runtime
apiSurface: source-clr
sourceFingerprint: ff84380ea554405b66d050258ef8a1ff1a1d2fbe7896cb39ee3f49f513de7030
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
