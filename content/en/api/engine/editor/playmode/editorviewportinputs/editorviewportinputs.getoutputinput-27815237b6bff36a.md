---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.27815237b6bff36a9ff3f1c38d978c15304ff9e5d03762404a97c688460ce601
symbol: engine:Inno.Editor.PlayMode:M:Inno.Editor.PlayMode.EditorViewportInputs.GetOutputInput(System.String,Inno.Input.InputSnapshot,System.Int32,System.Int32)
title: EditorViewportInputs.GetOutputInput
kind: api
owners:
- Inno.Editor.PlayMode
apiSurface: source-clr
sourceFingerprint: a556bfba2469ff87a412714e21a0a6471c79b92df87a7b9699046e6c891b7e98
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `viewportID`:** Registered rendering identity.

**Parameter `snapshot`:** The owning session's current immutable frame.

**Parameter `pixelWidth`:** Positive render-target width.

**Parameter `pixelHeight`:** Positive render-target height.

## Returns

Admitted output input, or suspended input when neither presentation nor automation holds focus.
