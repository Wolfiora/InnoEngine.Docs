---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.230d42a490b088d3729c501bebf87da46a794f76da89e6cf30d43b6565336af1
symbol: engine:Inno.Editor.Shaders:M:Inno.Editor.Shaders.ShaderDocuments.CaptureAssignment(Inno.Editor.Shaders.ShaderDocument,Inno.Core.Graphs.GraphDocument,System.Guid)
title: ShaderDocuments.CaptureAssignment
kind: api
owners:
- Inno.Editor.Shaders
apiSurface: source-clr
sourceFingerprint: bb87c01ee9ceedd16ba83092285891ad18c17a852cf60cb0861d5fbd55e8e7d4
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `source`:** Active source handle owned by this feature.

**Parameter `candidate`:** Caller-owned graph to copy through the standard graph codec.

**Parameter `token`:** Revision captured before preparing the candidate; execution rejects intervening writes, Undo and reopening.

## Returns

Independently owned assignment bytes and stable identities.
