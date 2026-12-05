---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.e418cfaf3d26a0ded479525446ae1eaa7bf4af73ea8886eee9a99cc5bc8fef2e
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorMenuContext.#ctor(InnoEditor.Core.EditorContext,InnoEditor.Interactions.EditorInteractions,System.String,System.Object,System.Collections.Generic.IReadOnlyList{System.Object})
title: EditorMenuContext.Constructor
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: ece11cd9018d32f0f2ba019ced65dae27f1c7daa6d3d1759df70043241da0d34
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `editor`:** The shared passive editor context.

**Parameter `interactions`:** The active interaction entry point.

**Parameter `area`:** The exact menu area being requested.

**Parameter `target`:** The optional object the menu operates on.

**Parameter `targets`:** Explicit borrowed targets captured by the presenting surface, or null for the primary target alone.

## Exceptions

**Exception `T:System.ArgumentNullException`:** Thrown when `editor` or `interactions` is `null`.

**Exception `T:System.ArgumentException`:** Thrown when `area` is empty.
