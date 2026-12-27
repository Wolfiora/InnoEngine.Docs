---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.c283a16bfa67569ef0d208aa34923c94fb2a4df004e352de099c93654fa92470
symbol: engine:Inno.Editor.UI:M:Inno.Editor.UI.UIDocumentPreview.Capture(Inno.Editor.Interactions.EditorDocumentContext,Inno.UI.UIContextOptions)
title: UIDocumentPreview.Capture
kind: api
owners:
- Inno.Editor.UI
apiSurface: source-clr
sourceFingerprint: 4fb90d244114935c3c0b46cf9ace6b3b24b129fd3b27fc70cd9585f40528360d
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `document`:** The live document borrowed from the current workspace.

**Parameter `options`:** The requested viewport size, density and context name.

## Returns

A complete frame and diagnostics. A failed candidate leaves any previously displayed frame with its caller.
