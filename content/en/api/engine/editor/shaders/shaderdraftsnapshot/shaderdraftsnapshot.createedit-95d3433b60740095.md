---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.95d3433b6074009527a754591b78bdca0fe4d827b935ea22a91a86f5aea6a45d
symbol: engine:Inno.Editor.Shaders:M:Inno.Editor.Shaders.ShaderDraftSnapshot.CreateEdit(Inno.Core.Collections.GraphDocument,System.String,Inno.Core.Serialization.SerializationRegistry)
title: ShaderDraftSnapshot.CreateEdit
kind: api
owners:
- Inno.Editor.Shaders
apiSurface: source-clr
sourceFingerprint: 3b2f2498fd2dcf18d546d7bd4789dec0f76056248e9f43b8d1b5e2be492f48ec
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `candidate`:** Detached graph after local changes.

**Parameter `name`:** History label for the edit.

**Parameter `serialization`:** Current local serialization registry.

## Returns

A copied edit for `F:Inno.Editor.Shaders.ShaderActionIDs.EDIT_DRAFT`. Execution rejects stale revisions.
