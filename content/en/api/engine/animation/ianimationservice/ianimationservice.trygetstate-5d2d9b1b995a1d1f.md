---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.5d2d9b1b995a1d1f9e73eb73348e591baf5bcfa421f68ec0d600ad10949a187b
symbol: engine:Inno.Animation:M:Inno.Animation.IAnimationService.TryGetState(Inno.Animation.AnimationPlaybackHandle,Inno.Animation.AnimationPlaybackState@,System.Single@)
title: IAnimationService.TryGetState
kind: api
owners:
- Inno.Animation
apiSurface: source-clr
sourceFingerprint: 7b62b35307f5ed3cd10f2b0fa633609c59aaede786e8b7a5f757e6e59a7a93c9
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `handle`:** Playback handle from this runtime generation.

**Parameter `state`:** Receives the current playback state when successful.

**Parameter `time`:** Receives the current clip-local time in seconds when successful, using the dominant motion for a controller.

## Returns

`true` when the handle still identifies a live playback.
