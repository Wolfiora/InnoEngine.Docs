---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.05a2a2755ff9031fb961618502048b39c5248cc48cbbef3cc1c162ed7540dc99
symbol: engine:Inno.Editor.Audio:M:Inno.Editor.Audio.IEditorAudioHost.GetPreviewState(Inno.Runtime.RuntimeSession,Inno.Audio.AudioVoiceHandle)
title: IEditorAudioHost.GetPreviewState
kind: api
owners:
- Inno.Editor.Audio
apiSurface: source-clr
sourceFingerprint: ae1c93836b665b97144daf7aa43197a6fd6e39914e4e07876dde01aecb0ea05a
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `session`:** The Edit session that owns the preview.

**Parameter `voice`:** The voice previously returned by preview playback.

## Returns

The current playback state, or `F:Inno.Audio.AudioPlaybackState.Invalid` after ownership ends.
