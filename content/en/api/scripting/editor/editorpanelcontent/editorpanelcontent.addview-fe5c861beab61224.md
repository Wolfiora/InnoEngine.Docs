---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.fe5c861beab61224374efc985ae6bf5a0cf00a378317c78aa9c63849a7e6f9d2
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorPanelContent.AddView``1(System.Func{System.Action{System.Action},``0})
title: EditorPanelContent.AddView
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: e4e9eba6af86193e120233a8a5052dfc3fc78c45d2bdc06f6951f8abb8062596
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Type parameters

**Type parameter `TView`:** The presentation's view type.

## Parameters

**Parameter `create`:** Creates a new unparented view for this visible interval. Submit edits through the supplied dispatcher so the host can reject callbacks after retirement and track draft changes.

## Remarks

The host unmounts the view and disposes it if it implements `T:System.IDisposable`. Create the view and submit edits on the Editor owner thread.
