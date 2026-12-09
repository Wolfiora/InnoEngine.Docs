---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.c58968411be6ed8f2c5a72aea654ef4e53fedba3f96ccc4c5ec2005a0a1914a7
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorPanel.Capture(Inno.Editor.Interactions.EditorState)
title: EditorPanel.Capture
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: c22e998d5584bfbe2738c00b31e3ff43cc4a34a24ac4a64e21ba5df9d93eb445
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `state`:** The writable parameter that receives the complete readable state for this panel.

## Remarks

Overriding this method opts the panel into project-state IO. Panels that keep the base implementation are never registered with the persistence coordinator and therefore perform no state reads or writes. Panel visibility is persisted separately for every registered panel.
