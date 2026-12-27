---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.5155bd51d17fa9949d28de5972c639b2fa84aee74fa201bc9d6c8bb3f1f71713
symbol: engine:Inno.Editor.Shaders:M:Inno.Editor.Shaders.ShaderDraftSnapshot.#ctor(Inno.Editor.Assets.AssetDraftAssignment,System.UInt64,System.Boolean,System.Boolean,System.Boolean,System.String,System.Collections.Generic.IReadOnlyDictionary{System.String,Inno.Rendering.Shaders.ShaderNodePort[]},System.Collections.Generic.IReadOnlyList{Inno.Core.Collections.GraphEndpoint},System.Collections.Generic.IReadOnlyDictionary{System.String,System.String})
title: ShaderDraftSnapshot.Constructor
kind: api
owners:
- Inno.Editor.Shaders
apiSurface: source-clr
sourceFingerprint: 953250b56df66a0f88e37e7dfca86eeb773d39493639d186729e44e697402339
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `assignment`:** Caller-owned graph bytes and the identities required to submit an edit.

**Parameter `revision`:** Monotonic presentation revision within this document.

**Parameter `isDirty`:** Whether the graph differs from its persisted source.

**Parameter `isAvailable`:** Whether the owner can use this graph.

**Parameter `readOnly`:** Whether the source is protected from writes.

**Parameter `error`:** Current persistence or import diagnostic.

**Parameter `ports`:** Typed ports keyed by serialized node identity.

**Parameter `missingPorts`:** Endpoints retained for unavailable declarations.

**Parameter `nodeErrors`:** Diagnostics keyed by serialized node identity.
