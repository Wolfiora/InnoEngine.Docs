---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.e44012fdf0e7dee0dfe2551babe604b164512282c31801afdf66a07bc3bffa61
symbol: engine:Inno.Engine.Default:M:Inno.Engine.Default.EngineSessionComposition.#ctor(Inno.Runtime.RuntimeSession,Inno.Animation.Runtime.AnimationRuntimeOptions,Inno.Adapter.IAdapterCatalog,Inno.Adapter.AdapterSelection,Inno.Input.Runtime.InputBackend,Inno.Audio.Runtime.AudioBackend,Inno.Assets.IAssetArtifactLookup,System.Func{Inno.Storage.IApplicationStorage})
title: EngineSessionComposition.Constructor
kind: api
owners:
- Inno.Engine.Default
apiSurface: source-clr
sourceFingerprint: bf3649595867fe2383ed9129c5403e0809e47ca7d401c1c07738e80e247af8d4
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `session`:** The session receiving the modules and services.

**Parameter `animation`:** Animation settings and property bindings for this session.

**Parameter `adapters`:** The host's neutral adapter catalog.

**Parameter `selection`:** The user's backend selections interpreted only by adapter factories.

**Parameter `inputBackend`:** Opens an independent connection to the input source selected for this session.

**Parameter `audioBackend`:** Device acquisition and playback settings selected for this session.

**Parameter `artifacts`:** The selected authoring or deployed artifact lookup.

**Parameter `createStorage`:** The host factory transferring one isolated storage service to the session.
