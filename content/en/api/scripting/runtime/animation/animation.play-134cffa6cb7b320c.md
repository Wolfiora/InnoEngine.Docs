---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.134cffa6cb7b320c216046e9c79817a5ab69b045162203474d09e62248309edc
symbol: scripting:Inno.Animation:M:InnoEngine.Animation.Animation.Play(InnoEngine.Animation.AnimationAsset,InnoEngine.Animation.AnimationTarget)
title: Animation.Play
kind: api
owners:
- Inno.Animation
apiSurface: editor-script
sourceFingerprint: f34ccd5a23e93fb8ba28eb39fd7f51e700274719b2a7181d0f5df34b19713ff8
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

## Returns

A generation-checked handle owned by this session.

## Exceptions

**Exception `T:System.ArgumentNullException`:** The controller definition is null.

**Exception `T:System.ArgumentException`:** The target or playback options are invalid.

**Exception `T:System.InvalidOperationException`:** The definition is missing or invalid, or no playback slot is available.
