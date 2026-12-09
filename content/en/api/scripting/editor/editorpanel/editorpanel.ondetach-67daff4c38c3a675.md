---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.67daff4c38c3a675d54689c9276eaaf9f25b93fe32a9d61f6af582377c5a48f8
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorPanel.OnDetach(InnoEditor.Interactions.EditorContext)
title: EditorPanel.OnDetach
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 071b8e4bb2ec9aef59b10a0884bed34b83f90dd9d004e67d5d56d9a36a5596ea
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `context`:** The shared editor context for the runtime being detached.

## Remarks

This includes failed attachment compensation. Retain unfinished resources when throwing RetirementPendingException and avoid repeating completed cleanup steps on the next attempt.
