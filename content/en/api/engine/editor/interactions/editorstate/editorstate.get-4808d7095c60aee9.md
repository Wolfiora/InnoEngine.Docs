---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.4808d7095c60aee9afcfe10d07b51cfbfd138c17e6513bb6f6e2eed537d8c6ae
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorState.Get``1(System.String,``0)
title: EditorState.Get
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 4560a4369c2f421244e58d451cea1ca71d5443c410d234816246ff6f7f223d01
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
