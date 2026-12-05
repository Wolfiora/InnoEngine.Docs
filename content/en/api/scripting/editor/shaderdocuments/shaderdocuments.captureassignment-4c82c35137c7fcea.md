---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.4c82c35137c7fcea298fbf61d21e5e052105a09c30d893c0c9c033e74dfff72d
symbol: scripting:Inno.Editor.Shaders:M:InnoEditor.Shaders.ShaderDocuments.CaptureAssignment(InnoEditor.Shaders.ShaderDocument,InnoEngine.Graphs.GraphDocument,System.Guid)
title: ShaderDocuments.CaptureAssignment
kind: api
owners:
- Inno.Editor.Shaders
apiSurface: editor-script
sourceFingerprint: 64f08de07cde00e5a3476abdafcdd824f8531fb4916eb8e7fe103d82359ca4de
apiScope: Editor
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
