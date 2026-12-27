---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.7680d21c11c89539c6077c60289596130b7e0e1426fe75bd027ede73ea66cc53
symbol: engine:Inno.Editor.PlayMode:T:Inno.Editor.PlayMode.EditorInputMonitor
title: EditorInputMonitor
kind: api
owners:
- Inno.Editor.PlayMode
apiSurface: source-clr
sourceFingerprint: 499b55dbedd4ee4bef45545f7127d1da7ad218d6763199979ee81f53fe0918ec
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
