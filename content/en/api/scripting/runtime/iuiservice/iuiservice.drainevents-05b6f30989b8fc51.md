---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.05b6f30989b8fc51ba6acd5395229775023563f174e27c8651c99edf0d8b9aaf
symbol: scripting:Inno.UI:M:InnoEngine.UI.IUIService.DrainEvents(InnoEngine.UI.UIContextHandle,InnoEngine.UI.UIDocumentHandle)
title: IUIService.DrainEvents
kind: api
owners:
- Inno.UI
apiSurface: editor-script
sourceFingerprint: ecae12a2e9c884d55f5a395e6e27f6347ab8e03ed402daac1d6b75ec3de40a52
apiScope: Runtime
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
