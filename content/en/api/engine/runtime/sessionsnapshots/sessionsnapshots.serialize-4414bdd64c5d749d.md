---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.4414bdd64c5d749d92f9a9a06a7181481ea1ac1349f79fdb3ef7b8f3ab2ed432
symbol: engine:Inno.Runtime:M:Inno.Runtime.SessionSnapshots.Serialize``1(``0,System.Threading.CancellationToken)
title: SessionSnapshots.Serialize
kind: api
owners:
- Inno.Runtime
apiSurface: source-clr
sourceFingerprint: f14ba16c798006143acde2d942550ce90ab2a5c71e18a15ff22f8bead217bdc1
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Type parameters

**Type parameter `T`:** The exact concrete serializable model declaration, with no live identity-bearing state except asset references.

## Parameters

**Parameter `value`:** Borrowed non-null state that must remain unchanged during this synchronous call.

**Parameter `cancellationToken`:** Checked before admission and after conversion. Cancellation does not interrupt an executing user converter.

## Returns

Independently owned engine-format bytes that the caller may persist, modify or retain across plugin replacement.

## Exceptions

**Exception `T:System.InvalidOperationException`:** No live owner-thread scope exists, a declaration contains live engine objects, or the converter rejects the model.

**Exception `T:System.NotSupportedException`:** The custom session did not compose asset reference resolution.

**Exception `T:System.OperationCanceledException`:** Cancellation was observed before returning the encoded result.
