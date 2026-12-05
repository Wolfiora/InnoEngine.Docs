---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.d65031d8edd2e765b7c14cff1490fc3c158452b3d1a6c60f0c44ac56dd5a5372
symbol: scripting:Inno.Editor.Core:M:InnoEditor.Core.EditorPanel.OnClose(InnoEditor.Core.EditorContext)
title: EditorPanel.OnClose
kind: api
owners:
- Inno.Editor.Core
apiSurface: editor-script
sourceFingerprint: 438f45332b59aa294e8df28fe8b2af84db9e17dbfa445c4f70a9c1e3ba071977
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `context`:** The borrowed owner-thread context; scene and feature services are still available.

## Remarks

Dispose panel-owned previews and action clients here. Throw RetirementPendingException when work has not drained, retaining unfinished resources for the next attempt. Do not repeat completed cleanup steps. This also compensates partial OnOpen failure and never depends on another rendered frame.
