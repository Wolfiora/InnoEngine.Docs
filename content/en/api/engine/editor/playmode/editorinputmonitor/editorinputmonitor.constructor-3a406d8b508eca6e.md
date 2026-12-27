---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.3a406d8b508eca6e56a0161e008dc9b63d0120aa4847891430e8bb34214c46d1
symbol: engine:Inno.Editor.PlayMode:M:Inno.Editor.PlayMode.EditorInputMonitor.#ctor(System.Int64,System.Collections.Generic.IReadOnlyCollection{Inno.Core.Input.KeyCode},System.Collections.Generic.IReadOnlyCollection{Inno.Core.Input.MouseButton},System.Single,System.Single,System.Collections.Generic.IReadOnlyList{Inno.Editor.PlayMode.EditorInputDeviceReading},System.Collections.Generic.IReadOnlyDictionary{System.String,Inno.Editor.PlayMode.EditorInputActionReading},System.Collections.Generic.IReadOnlyList{Inno.Input.InputActionEdge},System.Collections.Generic.IReadOnlyList{System.String})
title: EditorInputMonitor.Constructor
kind: api
owners:
- Inno.Editor.PlayMode
apiSurface: source-clr
sourceFingerprint: 710c17bf65d100c97e65c5aeb77e77687c860da42280c933e238c3c43c6912b4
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
