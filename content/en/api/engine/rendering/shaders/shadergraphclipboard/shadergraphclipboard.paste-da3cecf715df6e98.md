---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.da3cecf715df6e9826470760b4ddefa294fb96546184aa69365b40ef0f718d03
symbol: engine:Inno.Rendering.Shaders:M:Inno.Rendering.Shaders.ShaderGraphClipboard.Paste(Inno.Core.Collections.GraphDocument,Inno.Core.Collections.GraphDocument,System.Boolean,System.Nullable{Inno.Core.Collections.GraphNodeID},Inno.Core.Serialization.SerializationRegistry,Inno.Core.Serialization.SerializationContext)
title: ShaderGraphClipboard.Paste
kind: api
owners:
- Inno.Rendering.Shaders
apiSurface: source-clr
sourceFingerprint: aa70fa3cb7da66169ccdde8f43dcd890be71a2b896d4c66ff83b8b795a421159
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `graph`:** Destination document, never changed.

**Parameter `fragment`:** Detached copied fragment, never changed.

**Parameter `preserveExternalStageReferences`:** Whether references to existing destination stages belong to the same document.

**Parameter `activeStage`:** Destination stage for copied non-stage nodes.

**Parameter `serialization`:** Current native converter registry.

**Parameter `context`:** Owner reference context.

## Returns

A complete candidate suitable for one History transaction.
