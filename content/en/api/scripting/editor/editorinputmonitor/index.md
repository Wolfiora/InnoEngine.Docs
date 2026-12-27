---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.633599f22ba4ab749fa1acc7af7fa9d2bbb64f19e122cf2c6344fd6f50fca27e
symbol: scripting:Inno.Editor.PlayMode:T:InnoEditor.PlayMode.EditorInputMonitor
title: EditorInputMonitor
kind: api
owners:
- Inno.Editor.PlayMode
apiSurface: editor-script
sourceFingerprint: dff7a3b7773529e1ddf4e1f6f7bbbd3a70267b7ad04a364887a5e5280e3525c3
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
