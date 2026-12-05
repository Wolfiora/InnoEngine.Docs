---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.53e8de1f2e92018ba0fe8d69b5b0597e4b0b9f4a757345442f4dd7c92289ab12
symbol: engine:Inno.Editor.Audio:M:Inno.Editor.Audio.EditorAudioHost.BindRuntimeSubsystem(Inno.Runtime.RuntimeSession)
title: EditorAudioHost.BindRuntimeSubsystem
kind: api
owners:
- Inno.Editor.Audio
apiSurface: source-clr
sourceFingerprint: 0d5c713153f8a4aa2a6ba05cbe3ff751f7ca07631f040e49f66aa225ab6a2e34
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `session`:** The explicit session owner; it is never exposed through subsystem contracts.

## Returns

A factory that creates and releases one isolated audio generation per session.
