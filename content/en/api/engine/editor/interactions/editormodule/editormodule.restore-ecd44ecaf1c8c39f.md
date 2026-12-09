---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.ecd44ecaf1c8c39f206fec9cb95ef354c7ecbe2db12cf49531cc61ead2dcf42e
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorModule.Restore(Inno.Editor.Interactions.EditorState)
title: EditorModule.Restore
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 130c238fa2363911bad4429283f854df17af6a4e858edf1352757dacc4665ea7
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `state`:** The read-only state parameter for this module. Missing or incompatible values return the fallback supplied to ```M:Inno.Editor.Interactions.EditorState.Get``1(System.String,``0)```.

## Remarks

This method is called only when `M:Inno.Editor.Interactions.EditorModule.Capture(Inno.Editor.Interactions.EditorState)` is overridden. It runs once after the module is started and before the module is allowed to capture replacement state.
