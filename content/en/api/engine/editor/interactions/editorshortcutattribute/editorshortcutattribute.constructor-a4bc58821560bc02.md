---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.a4bc58821560bc026f4385f36a9ef6459bd0de7498e64eec3d8a3644995fef5f
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorShortcutAttribute.#ctor(System.String,System.String,Inno.Core.Input.KeyCode,Inno.Core.Input.KeyModifier,System.Boolean)
title: EditorShortcutAttribute.Constructor
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: f940eae047c7b957de7411295452e5ea471c811f42b1bc507068d3cca7efe740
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
