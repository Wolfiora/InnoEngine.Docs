---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.4f45fe57c1a00a24c16a9dca045d8683990e2f518676a17a3d0911c13ae2dbe4
symbol: engine:Inno.UI:M:Inno.UI.IUIService.DrainEvents(Inno.UI.UIContextHandle,Inno.UI.UIDocumentHandle)
title: IUIService.DrainEvents
kind: api
owners:
- Inno.UI
apiSurface: source-clr
sourceFingerprint: 0a40a2a91bd409c01362809e3cb6225ef0e31c306fa5082c1f68806f2e31777f
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `context`:** The context that owns the requested document or state.

**Parameter `document`:** When specified, consume only this document's events and leave other documents' events pending.

## Returns

Events emitted since the preceding drain, in dispatch order.
