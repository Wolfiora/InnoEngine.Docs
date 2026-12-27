---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.590d054c8f49a5440911807fd431c044b08e3b3cfbd6e5716bd67f551e8d9cf7
symbol: engine:Inno.Editor.Audio:M:Inno.Editor.Audio.EditorAudioHost.#ctor(Inno.Extensibility.Types.TypeCatalog,Inno.Assets.IAssetArtifactLookup,Inno.Core.Diagnostics.DiagnosticHub,System.Func{Inno.Audio.IAudioDevice},System.Func{Inno.Audio.AudioProjectSettings},System.Boolean)
title: EditorAudioHost.Constructor
kind: api
owners:
- Inno.Editor.Audio
apiSurface: source-clr
sourceFingerprint: 57285a6aad54281ab1bc6c1ebb8d36cc4662fccfe76e9a5be69a969aa3b2038b
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `types`:** Active type catalog used for provider and mixer extension generations.

**Parameter `artifacts`:** Authoring artifact lookup used by Edit and local Preview sessions.

**Parameter `diagnostics`:** Shared Editor diagnostic hub that owns current audio issues.

**Parameter `deviceFactory`:** Required host-owned backend-neutral device factory.

**Parameter `settingsProvider`:** Optional host-owned callback that returns the latest isolated audio project settings snapshot.

**Parameter `allowMutedDeviceFallback`:** Whether a device-factory failure may create a muted runtime instead of failing session startup.
