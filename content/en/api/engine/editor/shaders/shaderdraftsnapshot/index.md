---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.a5231e95430d1e1ffb5176c68390deba17ccb68f08b8918c5a80caee1843fec6
symbol: engine:Inno.Editor.Shaders:T:Inno.Editor.Shaders.ShaderDraftSnapshot
title: ShaderDraftSnapshot
kind: api
owners:
- Inno.Editor.Shaders
apiSurface: source-clr
sourceFingerprint: f20a2d9e13f9dbe2b4e60dc809f8666bbfe7eb0ecfe7a9169b12c7ea337efb60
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
