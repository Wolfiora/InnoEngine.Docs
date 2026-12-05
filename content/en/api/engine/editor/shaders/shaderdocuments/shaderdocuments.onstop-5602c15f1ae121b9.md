---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.5602c15f1ae121b95a4c913f70b08dde62c104e3cfd5e462952fcf8b89f2db3d
symbol: engine:Inno.Editor.Shaders:M:Inno.Editor.Shaders.ShaderDocuments.OnStop(Inno.Editor.Core.EditorContext)
title: ShaderDocuments.OnStop
kind: api
owners:
- Inno.Editor.Shaders
apiSurface: source-clr
sourceFingerprint: 1638f63d6a9f50a917c76eb7e7c3ba7bc82bcf9e4dfe47eba9ac5731365f3b3b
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
