---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.0bed6f6d5b43421d2fef15d8307169fb90ac4f0b7a8763da7b1f6c48f359e3ec
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorState.Set``1(System.String,``0)
title: EditorState.Set
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: b84a22ce206cce3576fb9e591613bc7ac99bb0a58270a005a2eac3bb9de58ba4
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
