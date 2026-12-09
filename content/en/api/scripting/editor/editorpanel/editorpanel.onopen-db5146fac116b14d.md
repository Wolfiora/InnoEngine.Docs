---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.db5146fac116b14dcba8e3e7ae1271331150f192d29eeba217b17d0e1e5c95e4
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorPanel.OnOpen(InnoEditor.Interactions.EditorContext)
title: EditorPanel.OnOpen
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 7039482b3fd1e4c591ce68f8ec0fbc31ae37dbd47e452b22c0a9a9645d686720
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
