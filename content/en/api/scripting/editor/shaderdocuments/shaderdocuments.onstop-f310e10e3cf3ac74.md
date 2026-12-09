---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.f310e10e3cf3ac74938c17266105d2c90ce82fa4af5bd6e57ea53950a4e8c7e7
symbol: scripting:Inno.Editor.Shaders:M:InnoEditor.Shaders.ShaderDocuments.OnStop(InnoEditor.Interactions.EditorContext)
title: ShaderDocuments.OnStop
kind: api
owners:
- Inno.Editor.Shaders
apiSurface: editor-script
sourceFingerprint: 217a4fad4acc9de12a0922e76f123a74a0500eb08a7f48849d48429ff537c947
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
