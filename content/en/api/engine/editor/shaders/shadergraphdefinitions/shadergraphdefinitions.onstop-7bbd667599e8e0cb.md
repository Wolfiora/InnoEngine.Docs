---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.7bbd667599e8e0cbee8870473cff5876f6ed55ab42c6ceb0f771c3f069262dd3
symbol: engine:Inno.Editor.Shaders:M:Inno.Editor.Shaders.ShaderGraphDefinitions.OnStop(Inno.Editor.Core.EditorContext)
title: ShaderGraphDefinitions.OnStop
kind: api
owners:
- Inno.Editor.Shaders
apiSurface: source-clr
sourceFingerprint: 378217d7afecc0e482e5799d244b3f8278b8f85e91824a159b1f5888b53e40fb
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
