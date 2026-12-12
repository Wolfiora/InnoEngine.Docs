---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.8adba8e08dfa2de5e71b11118986e00cb53a76755747005ecce5356f0a607f2b
symbol: engine:Inno.Rendering.Assets.Authoring:M:Inno.Rendering.Assets.Authoring.ShaderGraphArtifact.Encode(Inno.Core.Collections.GraphDocument,System.Collections.Generic.IReadOnlyDictionary{Inno.Core.Collections.GraphNodeID,System.Byte[]},Inno.Core.Serialization.SerializationRegistry,Inno.Core.Collections.GraphDocument)
title: ShaderGraphArtifact.Encode
kind: api
owners:
- Inno.Rendering.Assets.Authoring
apiSurface: source-clr
sourceFingerprint: f618e63b7bee12ad069142118c5a6c9c8341d7cb8f4a68078b78866993de61d0
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `graph`:** Authored graph with original node and port identities.

**Parameter `sources`:** Frozen function bundles keyed by source node identity.

**Parameter `serialization`:** Owner native converter registry.

**Parameter `program`:** Target-expanded explicit stages, or null when the authored graph already contains them.

## Returns

Deterministic authoring artifact bytes without live objects.
