---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.8f8c325bdc5759cb3a1e334c6ad27d47f287c0f9153469a8927db48ee532e156
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorModule.Restore(InnoEditor.Interactions.EditorState)
title: EditorModule.Restore
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 547c492a5ba55751593d706bb61ae652373adeb1f96e2fc5c233ff11805562e2
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `state`:** The read-only state parameter for this module. Missing or incompatible values return the fallback supplied to ```M:InnoEditor.Interactions.EditorState.Get``1(System.String,``0)```.

## Remarks

This method is called only when `M:InnoEditor.Interactions.EditorModule.Capture(InnoEditor.Interactions.EditorState)` is overridden. It runs once after the module is started and before the module is allowed to capture replacement state.
