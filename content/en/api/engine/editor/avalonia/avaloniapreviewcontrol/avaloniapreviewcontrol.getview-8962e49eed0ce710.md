---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.8962e49eed0ce710b1b213f29b4e5cf230f6436613d76263d70eb3580e6f461e
symbol: engine:Inno.Editor.Avalonia:M:Inno.Editor.Avalonia.AvaloniaPreviewControl.GetView``1
title: AvaloniaPreviewControl.GetView
kind: api
owners:
- Inno.Editor.Avalonia
apiSurface: source-clr
sourceFingerprint: a75c416eca138e0c7433762a8caf6e49e78d86a37e100f4b713edcb101d153f3
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Type parameters

**Type parameter `TView`:** A presentation view type assignable from the preview surface, such as Avalonia's Control.

## Returns

The same view for the lifetime of this preview. Mount it in only one parent at a time.

## Exceptions

**Exception `T:System.InvalidOperationException`:** The requested view type does not match the preview's presentation.
