---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.b0f065759e73e4a4e92240e0cebe2ce0f191c355945dbd4ef191d6421466e19b
symbol: engine:Inno.Rendering.Shaders:M:Inno.Rendering.Shaders.ShaderTargetRegistry.Expand(Inno.Core.Collections.GraphDocument,Inno.Core.Serialization.SerializationRegistry,Inno.Core.Serialization.SerializationContext,System.Threading.CancellationToken)
title: ShaderTargetRegistry.Expand
kind: api
owners:
- Inno.Rendering.Shaders
apiSurface: source-clr
sourceFingerprint: ead06c913a4f6b068ffb4fc0cec45ceddc29868729ae5c93b33fe07402b438ff
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `document`:** Authored source, never modified by this operation.

**Parameter `serialization`:** Current owner converters.

**Parameter `context`:** Complete owner reference context.

**Parameter `cancellationToken`:** Cancellation before and during extension invocation.

## Returns

Detached explicit stage graph consumed by the existing compiler.

## Exceptions

**Exception `T:Inno.Rendering.Shaders.ShaderTargetUnavailableException`:** The assigned target is absent from this generation.

**Exception `T:System.InvalidOperationException`:** The target returns an invalid result.
