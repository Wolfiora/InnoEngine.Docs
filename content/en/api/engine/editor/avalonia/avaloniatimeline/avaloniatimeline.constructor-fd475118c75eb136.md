---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.fd475118c75eb136a21d888254f8db6a8eea7b390f6c436050c413559644d52c
symbol: engine:Inno.Editor.Avalonia:M:Inno.Editor.Avalonia.AvaloniaTimeline.#ctor(System.Int32,System.Collections.Generic.IReadOnlyList{Inno.Editor.Core.EditorTimelineKey})
title: AvaloniaTimeline.Constructor
kind: api
owners:
- Inno.Editor.Avalonia
apiSurface: source-clr
sourceFingerprint: 59cb520b9376343c0ee04cd83893179dd79fbdb04830c6636a893255cb3d4beb
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `frameCount`:** The positive number of frames, starting at frame zero.

**Parameter `keys`:** The keys to display. Keys outside the frame range are ignored.

## Exceptions

**Exception `T:System.ArgumentOutOfRangeException`:** The frame count is less than one.
