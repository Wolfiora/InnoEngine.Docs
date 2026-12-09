---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.c5b91946fe726971b899dad9bcfa2e077535b8982559ab3eed9704f0eba5db2b
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorInspectorAttribute.#ctor(System.Type,System.Boolean)
title: EditorInspectorAttribute.Constructor
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 47096689c583f0a66bc59ed4b470e50b38cde01a2eb8a3b9db23a1d1b03ba9d0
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
