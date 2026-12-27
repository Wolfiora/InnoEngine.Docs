---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.6289afb00d585fb5fcd3581deccec46672ea1bba0194f8002ce82356a7049770
symbol: scripting:Inno.Animation:M:InnoEngine.Animation.Animation.TryGetState(InnoEngine.Animation.AnimationPlaybackHandle,InnoEngine.Animation.AnimationPlaybackState@,System.Single@)
title: Animation.TryGetState
kind: api
owners:
- Inno.Animation
apiSurface: editor-script
sourceFingerprint: cb5d331460b3e3ce70cac5bfb9262a81a5b753545019f0ab3693d69b5a9909c5
apiScope: Runtime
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
