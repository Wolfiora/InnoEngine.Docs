---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.2641a7640948bda6e16c8387acec3f144e54f725fc8d53d072930f7718811034
symbol: scripting:Inno.Editor.Interactions:T:InnoEditor.Interactions.EditorInspectorTarget
title: EditorInspectorTarget
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 629023949749425f93136b19da57afec62f14763174343a666113275480605b9
apiScope: Editor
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
