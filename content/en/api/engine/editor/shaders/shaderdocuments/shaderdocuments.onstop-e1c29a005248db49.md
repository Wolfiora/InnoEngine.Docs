---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.e1c29a005248db49632263cdfbab6d0dd9e02d497b8e25798ba8637bd465328e
symbol: engine:Inno.Editor.Shaders:M:Inno.Editor.Shaders.ShaderDocuments.OnStop(Inno.Editor.Interactions.EditorContext)
title: ShaderDocuments.OnStop
kind: api
owners:
- Inno.Editor.Shaders
apiSurface: source-clr
sourceFingerprint: c9a5f37bdaf5d64cf151a8d2d6152eaf826d9d21b08c98d43075861197223055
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
