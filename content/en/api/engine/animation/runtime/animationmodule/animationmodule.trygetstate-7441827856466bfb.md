---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.7441827856466bfbbd7fb052e0fa77301fa75e47db99f82ca95bbb54986942c5
symbol: engine:Inno.Animation.Runtime:M:Inno.Animation.Runtime.AnimationModule.TryGetState(Inno.Animation.AnimationPlaybackHandle,Inno.Animation.AnimationPlaybackState@,System.Single@)
title: AnimationModule.TryGetState
kind: api
owners:
- Inno.Animation.Runtime
apiSurface: source-clr
sourceFingerprint: 748b3d5f36c5b92cb898624bcf4033fa29058211da3f6c15cb6a6cf9bc4ec4ef
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `handle`:** Playback handle produced by this runtime generation.

**Parameter `state`:** Receives the live playback state, or the default value when the handle is stale.

**Parameter `time`:** Receives clip-local time in seconds, using the dominant motion for a controller, or zero when the handle is stale.

## Returns

`true` when the handle identifies a live playback; otherwise, `false`.
