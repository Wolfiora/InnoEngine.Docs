---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.6f1c5acc9005aa4f4a8482be4a1c825f0fedcc2d756f90856c366cd9f41cc8db
symbol: engine:Inno.Animation:M:Inno.Animation.Animation.TryGetState(Inno.Animation.AnimationPlaybackHandle,Inno.Animation.AnimationPlaybackState@,System.Single@)
title: Animation.TryGetState
kind: api
owners:
- Inno.Animation
apiSurface: source-clr
sourceFingerprint: aa429d323ee3d0a3df6f70c556554677899d5069db4d0ec2bbe566f8695a6952
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `handle`:** Playback handle to query.

**Parameter `state`:** Receives current playback state.

**Parameter `time`:** Receives clip-local time in seconds, using the dominant motion for a controller.

## Returns

`true` when the handle was live.
