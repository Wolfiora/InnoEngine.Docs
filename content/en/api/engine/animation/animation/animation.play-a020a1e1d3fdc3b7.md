---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.a020a1e1d3fdc3b7ec9deeb2519be407c2abb1b5b7b1c0885967277448c480d8
symbol: engine:Inno.Animation:M:Inno.Animation.Animation.Play(Inno.Animation.AnimationAsset,Inno.Animation.AnimationTarget,Inno.Animation.AnimationPlayOptions)
title: Animation.Play
kind: api
owners:
- Inno.Animation
apiSurface: source-clr
sourceFingerprint: 0dc09cd4b7b86f7f8359bf797545d31c4447a25546231873f69c3621129c863b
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
