---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.ec82b42ff73c73824dd84ca145ce8c3a4098c34a4f9a4465a57c010dc3e21b44
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorPanelContent.AddView``1(System.Func{System.Action{System.Action},``0})
title: EditorPanelContent.AddView
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: ef2387525846d63b363251efd00782f5b1e97d9bde416992297fd2c3607ce723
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
