---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.984e49a7c61da101063fc93e933c78d72c95647aaf7936b084010371da7a94ba
symbol: engine:Inno.Editor.ImGui:M:Inno.Editor.ImGui.ImGuiWidget.ImGuiWidget.BeginPropertyEdit(Inno.Editor.Interactions.IEditorActions,System.String,System.String)
title: ImGuiWidget.BeginPropertyEdit
kind: api
owners:
- Inno.Editor.ImGui
apiSurface: source-clr
sourceFingerprint: c251e02329d37160d792b011d8964b7e591849a4bbaf56c733f970ed022bc2f6
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `actions`:** The shared action owner receiving explicit property updates.

**Parameter `path`:** The stable owner-qualified property path.

**Parameter `name`:** The operation name shown by Undo and Redo.

## Exceptions

**Exception `T:System.InvalidOperationException`:** A previous gesture cannot complete or History rejects the transaction.
