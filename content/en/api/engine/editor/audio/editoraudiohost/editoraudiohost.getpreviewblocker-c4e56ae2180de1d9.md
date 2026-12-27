---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.c4e56ae2180de1d96f6a88f6207214bdf0be10f7a2854b53803b683ee0ae8229
symbol: engine:Inno.Editor.Audio:M:Inno.Editor.Audio.EditorAudioHost.GetPreviewBlocker(Inno.Runtime.RuntimeSession,Inno.Audio.AudioClipMetadata)
title: EditorAudioHost.GetPreviewBlocker
kind: api
owners:
- Inno.Editor.Audio
apiSurface: source-clr
sourceFingerprint: 039964e3840cfb605bbc25f08296e7ffa9e069c7a8dd7581a30bbfdf6b5d3263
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
