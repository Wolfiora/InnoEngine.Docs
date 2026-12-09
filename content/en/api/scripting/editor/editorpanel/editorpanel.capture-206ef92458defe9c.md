---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.206ef92458defe9ccb76884f5525bd3f050ac69bf8d2ea30c081e7e8e781a61f
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorPanel.Capture(InnoEditor.Interactions.EditorState)
title: EditorPanel.Capture
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: a4ecd3e3d213470690ad146bab204e4f00c7350e74cd5971c27633008387f8a4
apiScope: Editor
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
