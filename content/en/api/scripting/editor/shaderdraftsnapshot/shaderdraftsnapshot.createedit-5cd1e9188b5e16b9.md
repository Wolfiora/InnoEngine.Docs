---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.5cd1e9188b5e16b92264a85adcfbd27fb4b79aefa71f423931e60609c9d4032e
symbol: scripting:Inno.Editor.Shaders:M:InnoEditor.Shaders.ShaderDraftSnapshot.CreateEdit(InnoEngine.Graphs.GraphDocument,System.String,InnoEngine.Serialization.SerializationRegistry)
title: ShaderDraftSnapshot.CreateEdit
kind: api
owners:
- Inno.Editor.Shaders
apiSurface: editor-script
sourceFingerprint: ef6f3a56e1b11e57dfe3f085f627b8f7495d1f7e51a3a56090ba3159466434c3
apiScope: Editor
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

A copied edit for `F:InnoEditor.Shaders.ShaderActionIDs.EDIT_DRAFT`. Execution rejects stale revisions.
