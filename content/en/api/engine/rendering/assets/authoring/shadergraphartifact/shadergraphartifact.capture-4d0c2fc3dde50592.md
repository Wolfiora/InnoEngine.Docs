---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.4d0c2fc3dde50592bc6b7ca2932393f01c597c5a7ff70ee50fe3f9dc19404b3f
symbol: engine:Inno.Rendering.Assets.Authoring:M:Inno.Rendering.Assets.Authoring.ShaderGraphArtifact.Capture(Inno.Core.Collections.GraphDocument,Inno.Extensibility.Types.TypeCatalog,Inno.Core.Serialization.SerializationRegistry,Inno.Core.Serialization.SerializationContext,System.Func{System.Guid,System.String,System.Byte[]},System.Func{System.Guid,System.String,Inno.Core.Collections.GraphDocument},System.Threading.CancellationToken)
title: ShaderGraphArtifact.Capture
kind: api
owners:
- Inno.Rendering.Assets.Authoring
apiSurface: source-clr
sourceFingerprint: 33f76c5eb9df29800b9871dec2504dc4733c3eaa2c6ea2c13ea06065443005e6
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `graph`:** Detached authoring document, including incomplete source records.

**Parameter `types`:** Current leased authoring generation.

**Parameter `serialization`:** Owner converters.

**Parameter `context`:** Complete owner reference and dependency context.

**Parameter `readSource`:** Reads an immutable function bundle by stable identity and diagnostic last-known path.

**Parameter `readGraph`:** Reads an authored Shader graph used as a reusable node, when the graph contains one.

**Parameter `cancellationToken`:** Cancellation before node expansion, target expansion and dependency reads.

## Returns

Native immutable authoring artifact bytes usable by import or isolated preview compilation.
