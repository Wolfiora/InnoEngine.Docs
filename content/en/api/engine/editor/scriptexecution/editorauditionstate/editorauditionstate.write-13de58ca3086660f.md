---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.13de58ca3086660ff020aa01a391d5f51a279f664fff62ed9353a10309241739
symbol: engine:Inno.Editor.ScriptExecution:M:Inno.Editor.ScriptExecution.EditorAuditionState.Write(System.Boolean,Inno.Audio.AudioPlaybackState,System.ValueTuple{Inno.Audio.AudioDeviceState,Inno.Audio.AudioStatistics,System.Collections.Generic.IReadOnlyList{Inno.Audio.AudioMixerBusState}},System.String)
title: EditorAuditionState.Write
kind: api
owners:
- Inno.Editor.ScriptExecution
apiSurface: source-clr
sourceFingerprint: 1b0c1e34a1c0d95a39e8943f425e53ab624fade5e464ac801c6555b651e05b5c
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `accepted`:** Whether the operation was admitted.

**Parameter `playback`:** The current voice lifecycle state.

**Parameter `audio`:** The device, counters, and bus state.

**Parameter `blocker`:** The reason a clip was rejected, if any.

## Returns

The detached wire response.
