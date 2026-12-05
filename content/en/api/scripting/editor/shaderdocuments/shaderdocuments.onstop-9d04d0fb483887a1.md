---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.9d04d0fb483887a196f582e9ed57148ea27af75d40a8ce23542236bd27fdb500
symbol: scripting:Inno.Editor.Shaders:M:InnoEditor.Shaders.ShaderDocuments.OnStop(InnoEditor.Core.EditorContext)
title: ShaderDocuments.OnStop
kind: api
owners:
- Inno.Editor.Shaders
apiSurface: editor-script
sourceFingerprint: b0c5209fff6b4b2498892a1fad50f91c84f3c0ceafbda23db2f619db80b3f4e0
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
