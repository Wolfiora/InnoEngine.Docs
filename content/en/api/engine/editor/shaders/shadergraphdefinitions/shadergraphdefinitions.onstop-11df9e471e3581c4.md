---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.11df9e471e3581c4564c52bcfdd495cdfbebe0987adbd8e5d39bba0de9ee9812
symbol: engine:Inno.Editor.Shaders:M:Inno.Editor.Shaders.ShaderGraphDefinitions.OnStop(Inno.Editor.Interactions.EditorContext)
title: ShaderGraphDefinitions.OnStop
kind: api
owners:
- Inno.Editor.Shaders
apiSurface: source-clr
sourceFingerprint: 9e4ad1724d85cd903bca4a68a0f332fd58b4da5be9b8a2bcf54b9d63abff2cdc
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
