---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.ae19a6cd00ffedad3fc725ada615e5ea6f61fd8c792deedc4387a0ff23ddc5f5
symbol: engine:Inno.Assets.Pipeline:M:Inno.Assets.Pipeline.AuthoringAssetScope.#ctor(Inno.Extensibility.Types.TypeCatalog,Inno.Core.Serialization.SerializationRegistry,Inno.Assets.AssetDatabase,System.Func{System.Guid,System.String,Inno.Scripting.Api.AuthoringDependency},System.Collections.Generic.IReadOnlyList{Inno.Scripting.Api.AuthoringDependency},System.Collections.Generic.ISet{System.Guid})
title: AuthoringAssetScope.Constructor
kind: api
owners:
- Inno.Assets.Pipeline
apiSurface: source-clr
sourceFingerprint: 9d95ca0c2b6ae629444538ea5dd128ad1340b71bf033ead1e1c5a516fbd680b1
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `types`:** Current worker type catalog.

**Parameter `serialization`:** Serializers for the same generation.

**Parameter `deployment`:** Borrowed runtime database for a rendered document. Standalone editing tools use detached inputs only.

**Parameter `read`:** Reads detached authoring properties by ID or by path when the ID is empty.

**Parameter `dependencies`:** References supplied with a draft or selected by the user.

**Parameter `unavailable`:** Collects missing element references during the host's reference discovery pass.
