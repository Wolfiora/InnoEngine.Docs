---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.b07836070fc476a2c7289afe7e55a702dba6dd1f6c09b0c644ab536210a08062
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorInspectorTarget.#ctor(System.Nullable{InnoEditor.Interactions.EditorObjectReference},System.String,System.Nullable{InnoEngine.Assets.AssetPath},System.Guid,System.Guid,System.Guid)
title: EditorInspectorTarget.Constructor
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: dc4494ace622d95b2d14f024291ce04b98efeb40efe627a4056df35f0e0b9935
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
