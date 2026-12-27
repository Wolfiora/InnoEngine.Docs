---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.e30370fbc1ef56c9b1e97bf8644664fcf4489cdf996d7b79eddc974fcb54c95d
symbol: scripting:Inno.Core.Collections:M:InnoEngine.Graphs.GraphValidator.Validate(InnoEngine.Graphs.GraphDocument,InnoEngine.Graphs.IGraphNodeDefinitionResolver,InnoEngine.Graphs.IGraphTypeConversion,System.Boolean)
title: GraphValidator.Validate
kind: api
owners:
- Inno.Core.Collections
apiSurface: editor-script
sourceFingerprint: 98d981dec87824d16971b9e58ba0a370074420a0eed15abf5b34e7152b485834
apiScope: Runtime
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
