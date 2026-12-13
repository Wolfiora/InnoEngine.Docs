---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.2e8a30b0b5a88a4aced4351e28bd8a13aa1f3f7c2ba7a645f62e9892840a914f
symbol: engine:Inno.Runtime:M:Inno.Runtime.RuntimeScenePreparation.Restore(System.Collections.Generic.IReadOnlyList{System.ReadOnlyMemory{System.Byte}},System.Nullable{System.Guid})
title: RuntimeScenePreparation.Restore
kind: api
owners:
- Inno.Runtime
apiSurface: source-clr
sourceFingerprint: ce9dd1de9000e7bc3f71f86a58c50f462e922505335fc838c478b9394739bdfd
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `payloads`:** Ordered scene buffers. Keep each buffer immutable until the next successful restore or disposal.

**Parameter `activeSceneID`:** The active scene in this checkpoint, or null to activate the first scene when present.

## Remarks

Call on the session owner. A failed restore requires discarding this candidate session.
