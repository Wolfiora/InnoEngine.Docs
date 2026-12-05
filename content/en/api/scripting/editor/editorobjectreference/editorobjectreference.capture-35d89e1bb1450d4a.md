---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.35d89e1bb1450d4a7f883e3f3c1ee8c534c6a508aa36319b6f0eeaeea0b6d3bd
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorObjectReference.Capture(InnoEngine.Core.IdentityObject)
title: EditorObjectReference.Capture
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: c31d4c71d8b5e7ae5906708b46e5fb78f38a760fbd94524a748691235c73d720
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `target`:** The borrowed live object.

## Returns

An immutable reference that remains readable after the object retires.

## Exceptions

**Exception `T:System.InvalidOperationException`:** The target no longer belongs to a live identity domain.
