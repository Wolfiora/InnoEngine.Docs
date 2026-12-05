---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.63c083ed33a609c7044fc6f275566b30e8790b0a1b40b69ece0d039b29dc35f7
symbol: engine:Inno.Audio.Runtime:M:Inno.Audio.Runtime.AudioRuntime.TryRecoverDevice(System.Func{Inno.Audio.IAudioDevice})
title: AudioRuntime.TryRecoverDevice
kind: api
owners:
- Inno.Audio.Runtime
apiSurface: source-clr
sourceFingerprint: cc397e73ace49f01d5e8e3c1c16a9758434ff172642f2ca0ddf06ad37251d63c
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
