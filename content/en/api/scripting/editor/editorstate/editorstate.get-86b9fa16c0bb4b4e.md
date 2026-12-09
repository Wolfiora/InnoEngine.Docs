---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.86b9fa16c0bb4b4e057baf8a8bca03644554e919b485235a532a0f7124807e60
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorState.Get``1(System.String,``0)
title: EditorState.Get
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 05f835ce96a4e263c5c2abe608007a7d9790a0423eefbfe17b4c6cecb23d52b8
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Type parameters

**Type parameter `T`:** The neutral value type expected by the caller.

## Parameters

**Parameter `key`:** The stable key local to the owning module or panel.

**Parameter `fallback`:** The value returned when the key is absent, malformed, or incompatible with `T`.

## Returns

The stored compatible value, or `fallback`.

## Exceptions

**Exception `T:System.ArgumentException`:** Thrown when `key` is empty.
