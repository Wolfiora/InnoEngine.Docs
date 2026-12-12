---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.bb85233bd087505d78f1dc3e24db052609480577e32d1070352c7e8333dfd5ed
symbol: engine:Inno.Rendering.Shaders:M:Inno.Rendering.Shaders.ShaderGraphProgramCompiler.Lower(Inno.Core.Collections.GraphDocument,System.String,System.Collections.Generic.IReadOnlyDictionary{Inno.Core.Collections.GraphNodeID,Inno.Rendering.Shaders.ShaderSourceModuleAnalysis},Inno.Core.Serialization.SerializationRegistry,Inno.Core.Serialization.SerializationContext,System.Threading.CancellationToken)
title: ShaderGraphProgramCompiler.Lower
kind: api
owners:
- Inno.Rendering.Shaders
apiSurface: source-clr
sourceFingerprint: 851d70ba616d12decd153cd183f43c25f807dd9afd3092e7168675a608edb849
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `document`:** Authored graph, copied before validation.

**Parameter `implementationID`:** Exact adapter implementation identity selected by the caller.

**Parameter `sources`:** Frozen function modules keyed by source node identity.

**Parameter `serialization`:** The owner converter registry.

**Parameter `context`:** The complete owner reference context.

**Parameter `cancellationToken`:** Cancellation between stages and node invocations.

## Returns

All typed passes, or diagnostics without a partial publishable program.
