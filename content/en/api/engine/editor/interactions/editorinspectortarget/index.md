---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.b7167037723745592540d05d94719601566b79de07c6261d2781a6b602bb68be
symbol: engine:Inno.Editor.Interactions:T:Inno.Editor.Interactions.EditorInspectorTarget
title: EditorInspectorTarget
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 21246514cc0209f2889ac1c2b7f386a235555a211e9dc092e8bb65d0e29bfc55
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
