---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.7bfd5b154837d2b4b64492f86e8de5f447bbea4474cbf94994be32411add0fa0
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorMenuContext.#ctor(Inno.Editor.Core.EditorContext,Inno.Editor.Interactions.EditorInteractions,System.String,System.Object,System.Collections.Generic.IReadOnlyList{System.Object})
title: EditorMenuContext.Constructor
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: d81ae89c00771fe6a0db2e601e0f9898562084c1ceadd606ff9882800413d7a8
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
