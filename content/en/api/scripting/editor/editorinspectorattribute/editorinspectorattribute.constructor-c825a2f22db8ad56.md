---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.c825a2f22db8ad566f5498d7e26f062e620d614d010a35ccbea48aef8ec334cc
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorInspectorAttribute.#ctor(System.Type,System.Boolean)
title: EditorInspectorAttribute.Constructor
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: b7586562a0a1900ccab206c5b349f7473639f2a35243060bc5ea29337ae4f8af
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `targetType`:** The class whose Inspector body can use this layout.

**Parameter `includeDerived`:** Whether to match derived classes when there is no closer registration.

## Exceptions

**Exception `T:System.ArgumentException`:** The target type is not a closed class type.

**Exception `T:System.ArgumentNullException`:** The target type is null.
