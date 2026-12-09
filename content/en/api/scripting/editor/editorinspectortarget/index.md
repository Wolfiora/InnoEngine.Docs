---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.2641a7640948bda6e16c8387acec3f144e54f725fc8d53d072930f7718811034
symbol: scripting:Inno.Editor.Interactions:T:InnoEditor.Interactions.EditorInspectorTarget
title: EditorInspectorTarget
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: e210400708cfa54891a322c3e0a09535565ce9186d8b58cdf47292bed9045f57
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

**Parameter `assetPath`:** The source path when inspecting a data asset draft.

**Parameter `documentID`:** The shared document identity when inspecting a data asset draft.

**Parameter `assetID`:** The source asset identity when inspecting a data asset draft.

**Parameter `revision`:** The captured draft revision when inspecting a data asset draft.

## Remarks

The presentation uses default layouts for multiple targets, missing targets and read-only selections. The target identifies its owner without holding a live object or draft.
