---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.4ba71ef4cc4e523f36e074761495bbf7c81d142b0327a98eb4f29be30005d729
symbol: engine:Inno.Core.Collections:M:Inno.Core.Collections.GraphValidator.Validate(Inno.Core.Collections.GraphDocument,Inno.Core.Collections.IGraphNodeDefinitionResolver,Inno.Core.Collections.IGraphTypeConversion,System.Boolean)
title: GraphValidator.Validate
kind: api
owners:
- Inno.Core.Collections
apiSurface: source-clr
sourceFingerprint: 28ce30631ad19afd4bf695e866f22f162474887667806fea6c1c2bdd91cc5bd5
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
