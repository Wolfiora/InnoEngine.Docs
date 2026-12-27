---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.8dacc552d01a9ced83d4ef885f3d2a7db2182a812d22b7a99d8bbf84b2094e8b
symbol: engine:Inno.Animation.Runtime:M:Inno.Animation.Runtime.AnimationModule.TryResolvePlayback(System.Guid,Inno.Animation.AnimationPlaybackHandle@)
title: AnimationModule.TryResolvePlayback
kind: api
owners:
- Inno.Animation.Runtime
apiSurface: source-clr
sourceFingerprint: 440ff8ea05307f548ee63ec7d9bbdac525a2d8c5ffcdad42ed8083d183cee2ae
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `playbackID`:** The logical playback identity captured before handoff.

**Parameter `handle`:** The current handle, or the default value if the playback has retired.

## Returns

True only for an active slot with the supplied identity.
