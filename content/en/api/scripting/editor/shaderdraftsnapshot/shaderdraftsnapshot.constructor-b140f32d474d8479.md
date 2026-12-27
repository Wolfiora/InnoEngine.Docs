---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.b140f32d474d8479d7baee81d4ae6b479ef798f58e13881494ed33ff80e8d707
symbol: scripting:Inno.Editor.Shaders:M:InnoEditor.Shaders.ShaderDraftSnapshot.#ctor(InnoEditor.Assets.AssetDraftAssignment,System.UInt64,System.Boolean,System.Boolean,System.Boolean,System.String,System.Collections.Generic.IReadOnlyDictionary{System.String,InnoEditor.Rendering.Shaders.ShaderNodePort[]},System.Collections.Generic.IReadOnlyList{InnoEngine.Graphs.GraphEndpoint},System.Collections.Generic.IReadOnlyDictionary{System.String,System.String})
title: ShaderDraftSnapshot.Constructor
kind: api
owners:
- Inno.Editor.Shaders
apiSurface: editor-script
sourceFingerprint: afd05d8a0d1b593d43fbcdf78fd1c9e8402bc18b9faa68a3a1c81cd57249e2c8
apiScope: Editor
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
