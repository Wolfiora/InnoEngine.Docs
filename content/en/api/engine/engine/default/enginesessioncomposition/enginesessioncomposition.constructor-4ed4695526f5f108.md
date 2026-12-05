---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.4ed4695526f5f1083e0b9512cfe7691b1c96bc01825635190f3cfa7197115c21
symbol: engine:Inno.Engine.Default:M:Inno.Engine.Default.EngineSessionComposition.#ctor(Inno.Runtime.RuntimeSession,Inno.Adapter.IAdapterCatalog,Inno.Adapter.AdapterSelection,Inno.Adapter.Input.IInputEventSource,Inno.Assets.IAssetArtifactLookup,System.Func{Inno.Audio.AudioProjectSettings},System.Func{Inno.Storage.IApplicationStorage},Inno.Runtime.Contracts.RuntimeSubsystemBinding)
title: EngineSessionComposition.Constructor
kind: api
owners:
- Inno.Engine.Default
apiSurface: source-clr
sourceFingerprint: 325662dc8ab650d06b42a6ff9972fbba5e923975324601b6f85cf0aef7c0c234
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `session`:** The isolated owner receiving these subsystems.

**Parameter `adapters`:** The host's neutral adapter catalog.

**Parameter `selection`:** The user's backend selections interpreted only by adapter factories.

**Parameter `inputSource`:** The host input source used to create isolated session readers.

**Parameter `artifacts`:** The selected authoring or deployed artifact lookup.

**Parameter `audioSettings`:** The portable audio defaults, captured during factory activation.

**Parameter `createStorage`:** The host factory transferring one isolated storage service to the session.

**Parameter `audioOverride`:** An optional product-specific audio owner, such as Editor preview/Play isolation.
