---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.86e39143c668330cb496fd54b7825525d17413d8f32d2bb0522b3ccfeef4f48e
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorContentPanel.OnOpen(InnoEditor.Interactions.EditorContext)
title: EditorContentPanel.OnOpen
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 2262086e47b82cbb2e5e854aa5ecdeaad1f8838eec9afe47387afa8c01133aa2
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
