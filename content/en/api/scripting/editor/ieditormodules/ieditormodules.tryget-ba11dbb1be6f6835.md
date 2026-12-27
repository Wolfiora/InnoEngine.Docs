---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.ba11dbb1be6f68358e637c0bb08839f1decc8eda9f5a5cddcb304e78f8fcaae5
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.IEditorModules.TryGet``1(``0@)
title: IEditorModules.TryGet
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: ff13c7fb5b449c5cbd48c43876d70f73d28318fff9fbe9e55f6580a7721921ba
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Type parameters

**Type parameter `TModule`:** The requested module type or capability interface.

## Parameters

**Parameter `module`:** Receives the live module when available; otherwise `null`.

## Returns

Whether a module was found in the current generation.

## Exceptions

**Exception `T:System.InvalidOperationException`:** The match is ambiguous or starting the requested module would create a dependency cycle.
