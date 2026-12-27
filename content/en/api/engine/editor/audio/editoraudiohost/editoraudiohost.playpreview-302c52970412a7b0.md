---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.302c52970412a7b095ef100775772dea746321d841baeeb2f202aee3c72d0474
symbol: engine:Inno.Editor.Audio:M:Inno.Editor.Audio.EditorAudioHost.PlayPreview(Inno.Runtime.RuntimeSession,Inno.Audio.AudioClipAsset,System.Nullable{Inno.Audio.AudioPlayOptions})
title: EditorAudioHost.PlayPreview
kind: api
owners:
- Inno.Editor.Audio
apiSurface: source-clr
sourceFingerprint: 5911debd71e2cef4cdf7bd0b6551550ad3bf91cdccccf9e449edb2533c498bd0
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `session`:** Active Edit Mode session.

**Parameter `clip`:** Imported audio clip to preview.

**Parameter `options`:** Optional playback parameters; omitted values use engine defaults.

## Returns

The new preview voice handle, or an invalid handle when playback is unavailable.

## Remarks

Replaces the current Editor preview without stopping other Edit session audio.
