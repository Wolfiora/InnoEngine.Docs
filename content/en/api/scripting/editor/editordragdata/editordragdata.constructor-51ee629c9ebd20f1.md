---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.51ee629c9ebd20f1c9fd0be66be883a3ff58b4ce221146ef3d73d3686d0ff6a3
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorDragData.#ctor(InnoEngine.Core.IdentityObject,System.String,System.Collections.Generic.IReadOnlyList{InnoEditor.Interactions.EditorObjectReference})
title: EditorDragData.Constructor
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 40979836849e52c41dee231785d47bb70ca8063f88371564ea0a51fe44d10477
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `source`:** The primary registered source object.

**Parameter `label`:** The human-readable drag preview label.

**Parameter `targets`:** Additional drag context as generation-safe target references.

## Exceptions

**Exception `T:System.ArgumentNullException`:** The source or target collection is null.

**Exception `T:System.InvalidOperationException`:** The primary source is not registered.
