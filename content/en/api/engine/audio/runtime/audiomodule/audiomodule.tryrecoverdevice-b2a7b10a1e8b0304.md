---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.b2a7b10a1e8b030435b600c7e3410c63aa257e1b178ca7010fbc446a2268b972
symbol: engine:Inno.Audio.Runtime:M:Inno.Audio.Runtime.AudioModule.TryRecoverDevice(System.Func{Inno.Audio.IAudioDevice})
title: AudioModule.TryRecoverDevice
kind: api
owners:
- Inno.Audio.Runtime
apiSurface: source-clr
sourceFingerprint: 4cd8c6ea0be3bb11a10a169e0bbeced28f874f4d7daf11f18915aa1b74151177
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `deviceFactory`:** Host-owned factory that creates a fresh initialized device candidate.

## Returns

`true` when output is ready, the active generation is offline, or a usable candidate was installed; otherwise `false` and the current muted or lost generation remains active.
