---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.402efe7fbb805d184b52f9e7f3a38fb62a276922c28c7cfb2e98860b32ca8341
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorPanel.SetOpen(System.Boolean)
title: EditorPanel.SetOpen
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 037004f42044dabfb83e3ccc5d40082b769a28de9433ea9918e8d6f46039854d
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
