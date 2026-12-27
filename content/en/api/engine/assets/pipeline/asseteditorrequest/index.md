---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.cf1a220b4003afb5ee252fa72d07b217c559154ad541868d589e3295eefd9df5
symbol: engine:Inno.Assets.Pipeline:T:Inno.Assets.Pipeline.AssetEditorRequest
title: AssetEditorRequest
kind: api
owners:
- Inno.Assets.Pipeline
apiSurface: source-clr
sourceFingerprint: e71c3b8e48dd5ef735122f462f543eeaecb38f441b13dbc7b563decc69cf8fcd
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
