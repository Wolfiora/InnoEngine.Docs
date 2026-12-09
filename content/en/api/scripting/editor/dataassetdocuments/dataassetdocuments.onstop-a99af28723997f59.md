---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.a99af28723997f5957d42d3aa600cb20aec7f1b06b545e1cbf823bd1306db1eb
symbol: scripting:Inno.Editor.Assets:M:InnoEditor.Assets.DataAssetDocuments.OnStop(InnoEditor.Interactions.EditorContext)
title: DataAssetDocuments.OnStop
kind: api
owners:
- Inno.Editor.Assets
apiSurface: editor-script
sourceFingerprint: 16a1970fd2edd374acd40ce40a70529e4f5ea78d75c2b2e545dd9f7a084e1fab
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `context`:** The shared editor context for the runtime being stopped.

## Remarks

This includes partial startup compensation. Pending retirement must throw RetirementPendingException and preserve unfinished ownership; completed steps must be idempotent across retries.
