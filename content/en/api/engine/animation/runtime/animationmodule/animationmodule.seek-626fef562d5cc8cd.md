---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.626fef562d5cc8cdb8e1fc13ff2566f813481960b3879a9b035e51a30a08bc7e
symbol: engine:Inno.Animation.Runtime:M:Inno.Animation.Runtime.AnimationModule.Seek(Inno.Animation.AnimationPlaybackHandle,System.Single)
title: AnimationModule.Seek
kind: api
owners:
- Inno.Animation.Runtime
apiSurface: source-clr
sourceFingerprint: 9a875e09d1c91c3f4e52dab3c774cb411a825526bee8ab8840b4bde5ddb97829
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `handle`:** Playback handle produced by this runtime generation.

**Parameter `time`:** Finite clip-local time in seconds.

## Returns

`true` when the handle was live and its time was updated; otherwise, `false`.

## Exceptions

**Exception `T:System.ArgumentOutOfRangeException`:** Thrown when `time` is not finite.
