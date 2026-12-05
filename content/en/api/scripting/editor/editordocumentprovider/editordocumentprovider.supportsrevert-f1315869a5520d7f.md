---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.f1315869a5520d7ff57a12c823a99abe438e2b71055527f43bf36574fd974a29
symbol: scripting:Inno.Editor.Interactions:P:InnoEditor.Interactions.EditorDocumentProvider.supportsRevert
title: EditorDocumentProvider.supportsRevert
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: b4de77ea7e867a21a6e353d6e017699207c94f00ca9dbfb54ae7655c9f67a283
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

A supporting provider records every draft mutation before returning success or failure. Revert must not write source files or perform effects that cannot be compensated by the workspace history.
