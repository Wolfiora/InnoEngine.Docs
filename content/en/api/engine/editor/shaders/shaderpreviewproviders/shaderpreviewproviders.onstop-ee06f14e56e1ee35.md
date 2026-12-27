---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.ee06f14e56e1ee354a5939cfe4b265f7002803714102de508d98d2d48e40e796
symbol: engine:Inno.Editor.Shaders:M:Inno.Editor.Shaders.ShaderPreviewProviders.OnStop(Inno.Editor.Interactions.EditorContext)
title: ShaderPreviewProviders.OnStop
kind: api
owners:
- Inno.Editor.Shaders
apiSurface: source-clr
sourceFingerprint: b25794c03ccb458e452c1d875acaeb8df5484d17ce24a60933c91140bed528b5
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
