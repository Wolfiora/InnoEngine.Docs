---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.8ab7208537d3779421986db476e55a8a24ac5a37337e3cea68c79a19d358ce33
symbol: engine:Inno.Assets.Pipeline:M:Inno.Assets.Pipeline.AssetEditorRequest.#ctor(System.Guid,System.Guid,System.Guid,System.Byte[],System.Boolean,Inno.Assets.Pipeline.AssetEditorChoice[],Inno.Scripting.Api.AuthoringDependency[],Inno.Assets.Pipeline.AssetEditorInput,System.String,System.Boolean,System.Guid[],System.Boolean)
title: AssetEditorRequest.Constructor
kind: api
owners:
- Inno.Assets.Pipeline
apiSurface: source-clr
sourceFingerprint: f9b20901201db17bea0922bc4f2ca8ee07f5538e521ed61358dfd18de4815cba
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `assetID`:** Document asset identity.

**Parameter `typeID`:** Native asset type.

**Parameter `revision`:** Current draft revision.

**Parameter `data`:** Native source envelope.

**Parameter `readOnly`:** Whether changes are prohibited.

**Parameter `choices`:** Compatible catalog entries.

**Parameter `dependencies`:** Frozen reference graph.

**Parameter `input`:** User interaction.

**Parameter `section`:** A settings path, an empty scene inspector path or null for a native asset.

**Parameter `resolved`:** Indicates that the host has attempted to resolve all element references.

**Parameter `siblings`:** Component declarations on the same object, without live scene identities.

**Parameter `referencesOnly`:** Stops after discovering direct asset references, without invoking an editor.
