---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.d85b5300760f994e4350dd7a2024d57381cbfb5b7f80e835e9d0715e6757163e
symbol: engine:Inno.Runtime:M:Inno.Runtime.RuntimeSession.RestoreSceneSet(System.Collections.Generic.IReadOnlyList{System.ReadOnlyMemory{System.Byte}},System.Nullable{System.Guid},Inno.Core.Serialization.SerializationContext,System.Action{Inno.Scene.GameScene})
title: RuntimeSession.RestoreSceneSet
kind: api
owners:
- Inno.Runtime
apiSurface: source-clr
sourceFingerprint: 67225ed7aab8ef8214b112f45d4035e161b84702a60af1e1390aa298ccf5dde3
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `payloads`:** Serialized scene graphs in hierarchy order. The caller retains the payloads through completion.

**Parameter `activeSceneID`:** The persistent identity of a scene in the payload set, or null to keep the first restored scene active.

**Parameter `context`:** The destination owner's serialization services, or null to resolve references through this session.

**Parameter `initialize`:** Optional callback to configure each restored scene inside this session before scene activation.

## Remarks

Call on the session owner before it starts advancing frames. Failure unloads scenes restored by this call.
