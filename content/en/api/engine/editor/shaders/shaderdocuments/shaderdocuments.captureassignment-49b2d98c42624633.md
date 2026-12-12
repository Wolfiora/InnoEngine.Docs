---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.49b2d98c42624633c519cff9596940cf61c37c1ffd11700a8d2e9de7cafa80bd
symbol: engine:Inno.Editor.Shaders:M:Inno.Editor.Shaders.ShaderDocuments.CaptureAssignment(Inno.Editor.Shaders.ShaderDocument,Inno.Core.Collections.GraphDocument,System.Guid)
title: ShaderDocuments.CaptureAssignment
kind: api
owners:
- Inno.Editor.Shaders
apiSurface: source-clr
sourceFingerprint: 68a756ecb5800f2e20f73baf2172e80a617a4f1b657bde2987ee8cdea2926184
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
