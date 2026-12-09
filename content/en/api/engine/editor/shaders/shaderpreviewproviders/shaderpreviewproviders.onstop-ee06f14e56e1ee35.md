---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.ee06f14e56e1ee354a5939cfe4b265f7002803714102de508d98d2d48e40e796
symbol: engine:Inno.Editor.Shaders:M:Inno.Editor.Shaders.ShaderPreviewProviders.OnStop(Inno.Editor.Interactions.EditorContext)
title: ShaderPreviewProviders.OnStop
kind: api
owners:
- Inno.Editor.Shaders
apiSurface: source-clr
sourceFingerprint: 9523bbd1dcaab51d633dc8e37ee6d544c16233e10600f0e40849a9ac34076978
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
