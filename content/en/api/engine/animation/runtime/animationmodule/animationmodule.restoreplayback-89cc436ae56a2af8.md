---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.89cc436ae56a2af8277035332aaabe93b12d7cdc18fe78a32695c70c77421549
symbol: engine:Inno.Animation.Runtime:M:Inno.Animation.Runtime.AnimationModule.RestorePlayback(Inno.Core.Serialization.SerializationRegistry,System.Func{System.Guid,Inno.Animation.AnimationTarget},System.ReadOnlyMemory{System.Byte})
title: AnimationModule.RestorePlayback
kind: api
owners:
- Inno.Animation.Runtime
apiSurface: source-clr
sourceFingerprint: 2b491fef5675ae0fe0bb8d05716d0fd97c8f0051aeb93e4902e2e2b81eca6c0d
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `serialization`:** The destination host registry.

**Parameter `resolve`:** Resolves each persistent destination in the prepared world, returning default when unavailable.

**Parameter `snapshot`:** The complete bounded payload from the source session, or empty memory to clear a previous preparation.

## Exceptions

**Exception `T:System.IO.InvalidDataException`:** The checkpoint is inconsistent, a destination is unavailable or the session lacks capacity.

**Exception `T:System.ObjectDisposedException`:** The session has retired.
