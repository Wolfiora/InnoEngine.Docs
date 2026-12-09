---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.b07836070fc476a2c7289afe7e55a702dba6dd1f6c09b0c644ab536210a08062
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorInspectorTarget.#ctor(System.Nullable{InnoEditor.Interactions.EditorObjectReference},System.String,System.Nullable{InnoEngine.Assets.AssetPath},System.Guid,System.Guid,System.Guid)
title: EditorInspectorTarget.Constructor
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 228b398585ad7d0a6ff447279798eeeb488b6e30535429031e7b433a808d10ec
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
