---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.b7167037723745592540d05d94719601566b79de07c6261d2781a6b602bb68be
symbol: engine:Inno.Editor.Interactions:T:Inno.Editor.Interactions.EditorInspectorTarget
title: EditorInspectorTarget
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 00f02e1398e1ccc9b9762f819528aaf22a44b78efc4b4910636a4e769776c73d
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `reference`:** The exact scene, object, component or system reference, when inspecting a scene selection.

**Parameter `moduleID`:** The active module's stable ID, when inspecting module configuration.

**Parameter `assetPath`:** The source path when inspecting an asset.

**Parameter `documentID`:** The shared document identity when inspecting an editable asset draft, or empty when no draft is open.

**Parameter `assetID`:** The source asset identity when inspecting an asset.

**Parameter `revision`:** The captured draft revision when inspecting a data asset draft.

## Remarks

The presentation uses default layouts for multiple or missing targets. A registered Inspector can display an installed native asset without an editable draft. The target identifies its owner without holding a live object or draft.
