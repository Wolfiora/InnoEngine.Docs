---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.a8ec7ab782ca095ab805600794e7bc98e13e83c49d0c1210bda0f8e66250fbb8
symbol: engine:Inno.Editor.Graph:M:Inno.Editor.Graph.GraphDocumentController.Paste(Inno.Editor.Graph.GraphClipboardData,Inno.Core.Collections.GraphPosition,System.Action{Inno.Core.Collections.GraphNodeRecord,System.Collections.Generic.IReadOnlyDictionary{Inno.Core.Collections.GraphNodeID,Inno.Core.Collections.GraphNodeID}})
title: GraphDocumentController.Paste
kind: api
owners:
- Inno.Editor.Graph
apiSurface: source-clr
sourceFingerprint: 050bc2620b195639404be92d66384034582147a0fd9249c6adb146e6265cfb36
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `clipboard`:** Detached neutral fragment.

**Parameter `offset`:** Offset added to every copied node position.

**Parameter `remapNode`:** Optional synchronous domain remapping of neutral node values after identity allocation. The callback is never stored in History.

## Returns

New node identities in clipboard document order.
