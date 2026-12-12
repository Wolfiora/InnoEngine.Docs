---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.55e0e186b6ae52130d8758b986ced09c58a8ee2957916a7a2d999568682ac3ae
symbol: engine:Inno.Editor.Assets:M:Inno.Editor.Assets.AssetDraftDocuments`1.#ctor(Inno.Assets.Pipeline.AssetPipeline,Inno.Core.Serialization.SerializationRegistry,Inno.Editor.Interactions.IEditorInteractionHost,System.String,System.String,System.String,System.String,System.Func{System.Byte[],`0},System.Func{`0,System.Byte[]})
title: AssetDraftDocuments<TAsset>.Constructor
kind: api
owners:
- Inno.Editor.Assets
apiSurface: source-clr
sourceFingerprint: d6385434705eb59e4838efddc60abfca200ab998d5e52446c379f2687bf42fdd
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `assets`:** Owner of source identities, serialization and import.

**Parameter `serialization`:** Host registry for neutral History and recovery records.

**Parameter `interactions`:** Shared documents and History services.

**Parameter `providerID`:** Stable unique document provider identifier.

**Parameter `historyKind`:** Stable protocol handled by the feature's registered History handler.

**Parameter `extension`:** Source extension including its leading dot.

**Parameter `label`:** Human-readable singular asset kind.

**Parameter `decode`:** Decodes caller-owned source bytes into a detached draft value.

**Parameter `encode`:** Encodes a detached draft into independently owned source bytes.
