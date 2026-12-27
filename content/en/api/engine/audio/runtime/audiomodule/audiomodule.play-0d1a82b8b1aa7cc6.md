---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.0d1a82b8b1aa7cc619199e5c3db12275a4179a2474fd7c9e69ac8cc3b4c59125
symbol: engine:Inno.Audio.Runtime:M:Inno.Audio.Runtime.AudioModule.Play(Inno.Audio.AudioClipAsset,Inno.Audio.AudioPlayOptions)
title: AudioModule.Play
kind: api
owners:
- Inno.Audio.Runtime
apiSurface: source-clr
sourceFingerprint: 27ad8776b0b968dc88456c3249bc3b0b749f33f72f93c14d177ebfca8db29b91
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `clip`:** Imported clip to prepare and play.

**Parameter `options`:** Immutable playback parameters.

## Returns

A preparing voice handle owned by the current device generation.

## Exceptions

**Exception `T:System.ArgumentException`:** Playback options are uninitialized. The request is rejected before asset acquisition or voice stealing.
