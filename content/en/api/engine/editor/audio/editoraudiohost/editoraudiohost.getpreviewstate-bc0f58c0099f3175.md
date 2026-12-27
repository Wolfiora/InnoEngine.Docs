---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.bc0f58c0099f31755787b8c59d7e260ddea715c71f5cc3bae07577fdcdd40361
symbol: engine:Inno.Editor.Audio:M:Inno.Editor.Audio.EditorAudioHost.GetPreviewState(Inno.Runtime.RuntimeSession,Inno.Audio.AudioVoiceHandle)
title: EditorAudioHost.GetPreviewState
kind: api
owners:
- Inno.Editor.Audio
apiSurface: source-clr
sourceFingerprint: 0c268edd402edbc00fdbc3ef06334041ff4f1abe5b739cd716799da69b7d4ac7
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
