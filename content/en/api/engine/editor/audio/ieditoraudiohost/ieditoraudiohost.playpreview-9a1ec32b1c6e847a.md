---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.9a1ec32b1c6e847a99d4396d14913e491084a946c75edc685fb2603851dc680c
symbol: engine:Inno.Editor.Audio:M:Inno.Editor.Audio.IEditorAudioHost.PlayPreview(Inno.Runtime.RuntimeSession,Inno.Audio.AudioClipAsset,System.Nullable{Inno.Audio.AudioPlayOptions})
title: IEditorAudioHost.PlayPreview
kind: api
owners:
- Inno.Editor.Audio
apiSurface: source-clr
sourceFingerprint: 055a8822fadc54a518f66be29463b6e3b0c09c3deac31125a43e198e9d810359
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
