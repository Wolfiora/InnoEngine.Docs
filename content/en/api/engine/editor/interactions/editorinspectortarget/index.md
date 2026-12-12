---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.b7167037723745592540d05d94719601566b79de07c6261d2781a6b602bb68be
symbol: engine:Inno.Editor.Interactions:T:Inno.Editor.Interactions.EditorInspectorTarget
title: EditorInspectorTarget
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 1db4560eb193168e3d396c1faa2c5cb420b179231d29e244072def936c546f92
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
