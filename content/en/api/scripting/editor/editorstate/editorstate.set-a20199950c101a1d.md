---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.a20199950c101a1d87a3e04ec7da246b7f908ef5fe1f72951c478728bddcc52d
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorState.Set``1(System.String,``0)
title: EditorState.Set
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 5c2b7acb500c603d798b298f06639c271e373663561e1639fe4df4fe85555890
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Type parameters

**Type parameter `T`:** The neutral value type supplied by the caller.

## Parameters

**Parameter `key`:** The stable key local to the owning module or panel.

**Parameter `value`:** The value to persist.

## Exceptions

**Exception `T:System.ArgumentException`:** Thrown when `key` is empty.

**Exception `T:System.InvalidOperationException`:** Thrown when the state parameter was supplied for restoration and is therefore read-only.

**Exception `T:System.NotSupportedException`:** Thrown when `value` cannot be represented by the runtime state serializer.
