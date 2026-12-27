---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.eead8345da7c5585fb368de8ac5d0600eba1c5fea9b1477119035fb5265482f9
symbol: scripting:Inno.Editor.Scene:M:InnoEditor.Scene.SceneEditBatch.MoveGameObjects(System.Collections.Generic.IReadOnlyList{InnoEditor.Scene.SceneObjectSnapshot},InnoEditor.Scene.ScenePlacement,System.Nullable{System.Int32})
title: SceneEditBatch.MoveGameObjects
kind: api
owners:
- Inno.Editor.Scene
apiSurface: editor-script
sourceFingerprint: f649badc7f2ec2ce78ed3360115ab7bfeab96925f4637bec5780ede0c45ed1ea
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `targets`:** Distinct object snapshots from the destination world. The batch copies the list.

**Parameter `placement`:** Placement inside the destination or relative to a sibling.

**Parameter `index`:** Insertion index after removing moving roots. Null appends for inside placement.
