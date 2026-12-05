---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.bd6cc3fb69a7fccde7dfad309cf897b749614e84a220b539f95b8455e87bac18
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.IEditorEvents.Read(System.Int64,System.Collections.Generic.IReadOnlyCollection{System.String},System.Int32)
title: IEditorEvents.Read
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 9455f78c946a576f1b27855f3e9755646ec0f99ac9d3326fdd0869512ce4c968
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `after`:** The last cursor already observed; zero reads from the oldest retained event.

**Parameter `kinds`:** The event families to return; empty returns every family.

**Parameter `count`:** The maximum number of events to return, from one through one thousand.

## Returns

The matching events, the next cursor and whether older events were discarded.
