---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.6669ea81580f3e13bf78898536373625adb5f396e10005da3ad3b3da10e0c958
symbol: scripting:Inno.Editor.Shaders:M:InnoEditor.Shaders.ShaderGraphDefinitions.OnStop(InnoEditor.Core.EditorContext)
title: ShaderGraphDefinitions.OnStop
kind: api
owners:
- Inno.Editor.Shaders
apiSurface: editor-script
sourceFingerprint: fb61cd3dc3e1baf65679db7907b06ba016a8f73b617fdf725b9dd927ec10a5b3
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
