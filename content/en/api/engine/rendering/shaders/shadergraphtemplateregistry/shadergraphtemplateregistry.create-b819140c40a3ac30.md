---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.b819140c40a3ac30e606a1656befa6cb00813a9026cf255cfa3b77052616532a
symbol: engine:Inno.Rendering.Shaders:M:Inno.Rendering.Shaders.ShaderGraphTemplateRegistry.Create(System.String,Inno.Core.Serialization.SerializationRegistry,Inno.Core.Serialization.SerializationContext)
title: ShaderGraphTemplateRegistry.Create
kind: api
owners:
- Inno.Rendering.Shaders
apiSurface: source-clr
sourceFingerprint: 8d89e8bd676b2206204177f67d447760de29d0b38f527b0793c908c589d3797b
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `id`:** Stable template identity from the creation menu.

**Parameter `serialization`:** Current owner converters.

**Parameter `context`:** Complete owner reference context.

## Returns

A detached graph; no provider instance crosses the invocation boundary.

## Exceptions

**Exception `T:System.InvalidOperationException`:** The selected template is unavailable.
