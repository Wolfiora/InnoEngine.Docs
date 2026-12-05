---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.984e7baf6e6b4da14e17765dd002acd091d611f0e5bfc9b14e12d1543b7eae8a
symbol: scripting:Inno.Input:M:InnoEngine.Input.InputChange.#ctor(InnoEngine.Input.InputChangeKind,InnoEngine.Input.KeyCode,InnoEngine.Input.MouseButton,InnoEngine.Mathematics.Vector2,InnoEngine.Input.KeyModifier,System.String,InnoEngine.Input.TextComposition,System.Boolean)
title: InputChange.Constructor
kind: api
owners:
- Inno.Input
apiSurface: editor-script
sourceFingerprint: 038f1895dc542754e88e581b1f2b72fb7f4e3cf1c8d68400833ed13bba9f6648
apiScope: Runtime
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `kind`:** The transition kind.

**Parameter `key`:** The physical key, when applicable.

**Parameter `button`:** The pointer button, when applicable.

**Parameter `position`:** Pointer coordinates for movement and button changes, or wheel delta for scrolling.

**Parameter `modifiers`:** Physical modifiers at the transition.

**Parameter `text`:** Committed text, when applicable.

**Parameter `composition`:** Uncommitted text for composition start or update.

**Parameter `repeat`:** Whether a key press is an auto-repeat.
