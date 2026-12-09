---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.584e49862c1a8db4ab4656c8efc4986140fdc0d50b56231956d4d47457f2008c
symbol: scripting:Inno.Editor.Shaders:M:InnoEditor.Shaders.ShaderGraphDefinitions.OnStop(InnoEditor.Interactions.EditorContext)
title: ShaderGraphDefinitions.OnStop
kind: api
owners:
- Inno.Editor.Shaders
apiSurface: editor-script
sourceFingerprint: 46a68ec3a9e2e943f296c795077e431ef2872d46cd4bbc66012c9040fab8a494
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
