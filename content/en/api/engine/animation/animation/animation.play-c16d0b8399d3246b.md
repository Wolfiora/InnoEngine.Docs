---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.c16d0b8399d3246be5acd373579ea6183e6451b6df4fde4d4aab169eab58c87b
symbol: engine:Inno.Animation:M:Inno.Animation.Animation.Play(Inno.Animation.AnimationAsset,Inno.Animation.AnimationTarget)
title: Animation.Play
kind: api
owners:
- Inno.Animation
apiSurface: source-clr
sourceFingerprint: c30ef18477fdf44a2306ed50542a09dec8f1de4cac5b5c0258120a6a0626ccc2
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
