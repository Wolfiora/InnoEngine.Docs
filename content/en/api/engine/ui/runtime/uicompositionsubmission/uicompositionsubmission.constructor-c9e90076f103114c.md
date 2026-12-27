---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.c9e90076f103114c2dd593f4397266ba4aecda0d08a0102e0ab901c03f5614f2
symbol: engine:Inno.UI.Runtime:M:Inno.UI.Runtime.UICompositionSubmission.#ctor(System.String,System.UInt64,Inno.Core.Mathematics.Rect,System.Single,Inno.Core.Mathematics.Color,Inno.UI.UIRenderFrame)
title: UICompositionSubmission.Constructor
kind: api
owners:
- Inno.UI.Runtime
apiSurface: source-clr
sourceFingerprint: ed666d3d70381b105dda25a0ee82f520ddd5eefa156949ddbd9903ca1f76c15b
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `viewID`:** The stable view or output identifier that owns this composition stream.

**Parameter `version`:** The strictly positive, monotonic per-view submission version.

**Parameter `viewport`:** The destination viewport rectangle in target pixel coordinates (supporting letterboxed or multi-view regions).

**Parameter `scale`:** The positive finite physical-to-logical scale factor for the view.

**Parameter `color`:** The finite RGBA color and alpha multiplier applied when compositing this UI layer.

**Parameter `frame`:** The immutable backend-neutral frame delta containing incremental resource updates, releases, and ordered draws.

## Exceptions

**Exception `T:System.ArgumentException`:** A view identifier, viewport, scale, or color channel is invalid.

**Exception `T:System.ArgumentOutOfRangeException`:** `version` is zero or `scale` is not positive and finite.
