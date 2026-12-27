---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.d8c51a112dffea3c26d916744857c5c0ffaa3ecb260be99c53fa0bb9d39c5237
symbol: engine:Inno.Editor.Audio:M:Inno.Editor.Audio.IEditorAudioHost.GetPreviewBlocker(Inno.Runtime.RuntimeSession,Inno.Audio.AudioClipMetadata)
title: IEditorAudioHost.GetPreviewBlocker
kind: api
owners:
- Inno.Editor.Audio
apiSurface: source-clr
sourceFingerprint: 412f874c34a37480e35860864e00754f50253d15569b09a30d06ab597f85812e
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `session`:** The Edit session that owns the clip preview.

**Parameter `metadata`:** Committed clip metadata from the asset pipeline.

## Returns

An availability message, or null when playback can be attempted.
