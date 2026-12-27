---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.2e1d15fdd871d173ddbbbdc79b0dad08bd34ef87289b33dd426c83fed140dd7f
symbol: engine:Inno.Runtime:M:Inno.Runtime.RuntimeScenePreparation.Restore(System.Collections.Generic.IReadOnlyList{System.ReadOnlyMemory{System.Byte}},System.Nullable{System.Guid},System.Boolean)
title: RuntimeScenePreparation.Restore
kind: api
owners:
- Inno.Runtime
apiSurface: source-clr
sourceFingerprint: ff0e86a85dd121e7c7bee397a0e064101500cfd7bdc75a7adf674942cf1ec464
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `payloads`:** Ordered scene buffers. Keep each buffer immutable until the next successful restore or disposal.

**Parameter `activeSceneID`:** The active scene in this checkpoint, or null to activate the first scene when present.

**Parameter `sameDeployment`:** Restore the exact running instances from a matching deployment.

## Remarks

Call on the session owner. A failed restore requires discarding this candidate session.
