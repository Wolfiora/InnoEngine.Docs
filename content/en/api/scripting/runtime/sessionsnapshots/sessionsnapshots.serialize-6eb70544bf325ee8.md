---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.6eb70544bf325ee8590a18b807dfb5d27899e310672b681ef62c46cf3e6867e6
symbol: scripting:Inno.Runtime:M:InnoEngine.Core.SessionSnapshots.Serialize``1(``0,System.Threading.CancellationToken)
title: SessionSnapshots.Serialize
kind: api
owners:
- Inno.Runtime
apiSurface: editor-script
sourceFingerprint: a605cf60f115753cb43cab3b38deb74670179753af1d1c8f597bb028bf6a71c9
apiScope: Runtime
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
