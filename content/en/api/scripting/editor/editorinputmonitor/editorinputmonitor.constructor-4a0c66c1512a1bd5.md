---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.4a0c66c1512a1bd5004a9cf60d27b67fa516d101f75e1e9f07deda49f07d2c53
symbol: scripting:Inno.Editor.PlayMode:M:InnoEditor.PlayMode.EditorInputMonitor.#ctor(System.Int64,System.Collections.Generic.IReadOnlyCollection{InnoEngine.Input.KeyCode},System.Collections.Generic.IReadOnlyCollection{InnoEngine.Input.MouseButton},System.Single,System.Single,System.Collections.Generic.IReadOnlyList{InnoEditor.PlayMode.EditorInputDeviceReading},System.Collections.Generic.IReadOnlyDictionary{System.String,InnoEditor.PlayMode.EditorInputActionReading},System.Collections.Generic.IReadOnlyList{InnoEngine.Input.InputActionEdge},System.Collections.Generic.IReadOnlyList{System.String})
title: EditorInputMonitor.Constructor
kind: api
owners:
- Inno.Editor.PlayMode
apiSurface: editor-script
sourceFingerprint: b88e960ed62b0973ab2c02c01013d5b5db3d4a42cea4f05d0f94953014cd973d
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `frameIndex`:** The sampled frame index, or zero outside Play.

**Parameter `keysPressed`:** The raw keys pressed during the frame.

**Parameter `buttonsPressed`:** The raw pointer buttons pressed during the frame.

**Parameter `pointerX`:** The raw horizontal pointer coordinate in window pixels.

**Parameter `pointerY`:** The raw vertical pointer coordinate in window pixels.

**Parameter `devices`:** The raw device readings for connected instances.

**Parameter `actions`:** The input action readings keyed by profile action ID.

**Parameter `edges`:** The activation edges in evaluation order.

**Parameter `diagnostics`:** Binding diagnostics for the sampled frame.
