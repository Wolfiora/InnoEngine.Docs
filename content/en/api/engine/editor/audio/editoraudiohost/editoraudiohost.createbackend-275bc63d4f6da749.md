---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.275bc63d4f6da749bab7c0e50250b3cee266fc40caa4ca889cf15272816c8476
symbol: engine:Inno.Editor.Audio:M:Inno.Editor.Audio.EditorAudioHost.CreateBackend(Inno.Runtime.RuntimeSession)
title: EditorAudioHost.CreateBackend
kind: api
owners:
- Inno.Editor.Audio
apiSurface: source-clr
sourceFingerprint: 5c35a3189864cb319a2187152e1b860433d02da8bd652e2283e7b059de9d82d9
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `session`:** The session that owns the audio module.

## Returns

A factory that creates and releases one isolated audio generation per session.

## Exceptions

**Exception `T:System.ArgumentException`:** The session is not an Edit or local Preview session.
