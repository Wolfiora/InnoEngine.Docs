---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.590d054c8f49a5440911807fd431c044b08e3b3cfbd6e5716bd67f551e8d9cf7
symbol: engine:Inno.Editor.Audio:M:Inno.Editor.Audio.EditorAudioHost.#ctor(Inno.Extensibility.Types.TypeCatalog,Inno.Assets.IAssetArtifactLookup,Inno.Core.Diagnostics.DiagnosticHub,System.Func{Inno.Audio.IAudioDevice},System.Func{Inno.Audio.AudioProjectSettings},System.Boolean)
title: EditorAudioHost.Constructor
kind: api
owners:
- Inno.Editor.Audio
apiSurface: source-clr
sourceFingerprint: b94447aef257f0bdea06f40fd10d8460a083cb7f0ad16ab7c4b610887e06d612
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `types`:** Active type catalog used for provider and mixer extension generations.

**Parameter `artifacts`:** Authoring artifact lookup shared by Edit and isolated Play sessions.

**Parameter `diagnostics`:** Shared Editor diagnostic hub that owns current audio issues.

**Parameter `deviceFactory`:** Required host-owned backend-neutral device factory.

**Parameter `settingsProvider`:** Optional host-owned callback that returns the latest isolated audio project settings snapshot.

**Parameter `allowMutedDeviceFallback`:** Whether a device-factory failure may create a muted runtime instead of failing session startup.
