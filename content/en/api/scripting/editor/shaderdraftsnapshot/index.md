---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.a82bc211c9ed0eae3c087f0af35d719fc71192c4b516cc5a940968ab832ded92
symbol: scripting:Inno.Editor.Shaders:T:InnoEditor.Shaders.ShaderDraftSnapshot
title: ShaderDraftSnapshot
kind: api
owners:
- Inno.Editor.Shaders
apiSurface: editor-script
sourceFingerprint: 68bfbfabf8a087a1c70f7879963f25c60ee591415462a2600de980245d04d080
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
