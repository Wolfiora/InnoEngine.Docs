---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.4ba71ef4cc4e523f36e074761495bbf7c81d142b0327a98eb4f29be30005d729
symbol: engine:Inno.Core.Collections:M:Inno.Core.Collections.GraphValidator.Validate(Inno.Core.Collections.GraphDocument,Inno.Core.Collections.IGraphNodeDefinitionResolver,Inno.Core.Collections.IGraphTypeConversion,System.Boolean)
title: GraphValidator.Validate
kind: api
owners:
- Inno.Core.Collections
apiSurface: source-clr
sourceFingerprint: 021fa6cd27265d22e513d5b44f383c195b38642eb85e89ed1f40ae70f98240c1
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `document`:** Graph document to validate without modifying it.

**Parameter `resolver`:** Active node definition resolver.

**Parameter `conversion`:** Optional directed type conversion policy.

**Parameter `allowCycles`:** Whether directed cycles are permitted.

## Returns

A deterministic validation result. Missing definitions remain warnings so documents stay editable.
