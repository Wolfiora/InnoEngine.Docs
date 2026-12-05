---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.6962f189fcc006b4aa97b9a275bfd759dfc9dce252bd538e8a25eee581277e2e
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorShortcutAttribute.#ctor(System.String,System.String,InnoEngine.Input.KeyCode,InnoEngine.Input.KeyModifier,System.Boolean)
title: EditorShortcutAttribute.Constructor
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 84d9cfe099b01cf3602e68785e580cc2fbedde1f091d49666979d5ccb378dd5d
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `action`:** Stable action ID to invoke; the annotated presentation type does not implement the action.

**Parameter `area`:** The exact focused area that accepts the shortcut, or an empty string for any area.

**Parameter `key`:** The non-modifier key that triggers the action.

**Parameter `modifiers`:** The exact additional modifier keys required by the gesture.

**Parameter `primary`:** Whether the platform primary modifier, Command on macOS or Control elsewhere, is required.
