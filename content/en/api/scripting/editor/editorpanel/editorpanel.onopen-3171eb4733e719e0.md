---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.3171eb4733e719e059502aae46ec00feb7ac92ccd1838c52989f38dbee063b55
symbol: scripting:Inno.Editor.Core:M:InnoEditor.Core.EditorPanel.OnOpen(InnoEditor.Core.EditorContext)
title: EditorPanel.OnOpen
kind: api
owners:
- Inno.Editor.Core
apiSurface: editor-script
sourceFingerprint: a31c3523b61b4f1329a04a27fd47b286b44d7d8ad982483c21cb85b5f572cb1f
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `context`:** The borrowed owner-thread Editor context.

## Remarks

Create panel-owned action clients and previews here. Opening again starts a new interval. If this callback fails, OnClose compensates partially acquired resources before detachment.
