---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.4fda028d7555469bcc060163f72058f46fe6f6bf7a05fa1596a309e464cd6d77
symbol: engine:Inno.Rendering.Shaders:M:Inno.Rendering.Shaders.ShaderGraphLoweringRequest.#ctor(Inno.Core.Collections.GraphDocument,System.Collections.Generic.IReadOnlyDictionary{System.String,Inno.Core.Collections.GraphEndpoint},System.String,System.Collections.Generic.IReadOnlyDictionary{Inno.Core.Collections.GraphNodeID,Inno.Rendering.Shaders.ShaderSourceModuleAnalysis},System.Collections.Generic.IReadOnlyDictionary{Inno.Core.Collections.GraphNodeID,Inno.Rendering.Shaders.ShaderIrStageInput})
title: ShaderGraphLoweringRequest.Constructor
kind: api
owners:
- Inno.Rendering.Shaders
apiSurface: source-clr
sourceFingerprint: f43ebfe514bf056c44840ca5b40e96bcc2116449d90d151beb860152c1ca61d7
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `graph`:** Nodes and edges in this stage region; canvas positions are not compilation inputs.

**Parameter `outputs`:** Named region results mapped to stable output endpoints.

**Parameter `implementationID`:** Exact source implementation key selected by the target.

**Parameter `sourceModules`:** Already analyzed source modules keyed by their source node identity.

**Parameter `stageInputs`:** Target-assigned stage inputs keyed by their input node identity.
