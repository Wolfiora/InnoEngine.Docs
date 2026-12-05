---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.da805daa866fa0a4b6fd0f1e9b25162d4ab16d8c7f5d2c59c460f3af9d92eced
symbol: scripting:Inno.Editor.Core:M:InnoEditor.Core.EditorPanel.SetOpen(System.Boolean)
title: EditorPanel.SetOpen
kind: api
owners:
- Inno.Editor.Core
apiSurface: editor-script
sourceFingerprint: fd2fe057957529e171caf3b9ba36af4a31fc9e5281340746a1575f75eb0e7c8b
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `open`:** Whether to open the panel at the next lifecycle boundary.

## Exceptions

**Exception `T:Inno.Core.Execution.RetirementPendingException`:** A previous open interval has not finished closing.

## Remarks

Called on the Editor owner thread. Authors request visibility through Editor actions. Initial restored visibility can be assigned before attachment. A close request immediately prevents drawing.
