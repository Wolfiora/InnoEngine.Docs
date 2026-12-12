---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.f6ad61ce600a501c8174006b47af01189662f021d43336cc4e79eadc6c2648dc
symbol: engine:Inno.Editor.Graph:M:Inno.Editor.Graph.GraphEditorModule.OpenDocument(System.Guid,Inno.Core.Collections.GraphDocument,Inno.Editor.Interactions.IEditorHistory)
title: GraphEditorModule.OpenDocument
kind: api
owners:
- Inno.Editor.Graph
apiSurface: source-clr
sourceFingerprint: 49cc38c77c420f11bc40edf3c56ca023aabd79c40bd263b6bd58f621a865d098
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `documentID`:** Persistent document identity; use the Asset identity for asset-backed graphs.

**Parameter `document`:** Mutable neutral document owned by the current asset generation.

**Parameter `history`:** Shared editor history used for every data mutation.

## Returns

A presentation-independent document controller.

## Exceptions

**Exception `T:System.InvalidOperationException`:** The bounded document owner is full.
