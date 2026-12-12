---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.48d203f5c09e27470557a6501e5c7086abe64c6ac53f4bb675e96c7b29166f1b
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorInspectorTarget.#ctor(System.Nullable{Inno.Editor.Interactions.EditorObjectReference},System.String,System.Nullable{Inno.Assets.AssetPath},System.Guid,System.Guid,System.Guid)
title: EditorInspectorTarget.Constructor
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: a0176da4dbb5b04251aaa3ce7488d425ccfd80e187408d6a9ba6229672c8b0a0
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `reference`:** The live scene, object, component or system identity, when inspecting a scene selection.

**Parameter `moduleID`:** The active module's stable ID, when inspecting module configuration.

**Parameter `assetPath`:** The source path when inspecting an asset.

**Parameter `documentID`:** The shared document identity when inspecting an editable asset draft, or empty when no draft is open.

**Parameter `assetID`:** The source asset identity when inspecting an asset.

**Parameter `revision`:** The captured draft revision when inspecting a data asset draft.

## Remarks

The presentation uses default layouts for multiple or missing targets. A registered Inspector can display an installed native asset without an editable draft. The target identifies its owner without holding a live object or draft.
