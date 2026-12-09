---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.e1c29a005248db49632263cdfbab6d0dd9e02d497b8e25798ba8637bd465328e
symbol: engine:Inno.Editor.Shaders:M:Inno.Editor.Shaders.ShaderDocuments.OnStop(Inno.Editor.Interactions.EditorContext)
title: ShaderDocuments.OnStop
kind: api
owners:
- Inno.Editor.Shaders
apiSurface: source-clr
sourceFingerprint: c2e03d7a3a2b2de7734e1f3e2b2fa87ac973f527bdafa933b132b36e0b26346c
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
