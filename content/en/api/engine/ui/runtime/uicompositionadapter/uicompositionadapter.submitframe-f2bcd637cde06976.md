---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.f2bcd637cde0697634fe116bb556106acd11dc3062da8390481cee456fe70fd9
symbol: engine:Inno.UI.Runtime:M:Inno.UI.Runtime.UICompositionAdapter.SubmitFrame(Inno.UI.UIRenderFrame,System.Nullable{Inno.Core.Mathematics.Rect},System.Nullable{Inno.Core.Mathematics.Color})
title: UICompositionAdapter.SubmitFrame
kind: api
owners:
- Inno.UI.Runtime
apiSurface: source-clr
sourceFingerprint: 6ebbd01611b6d2cb28bd70bf0933d657895fe4a0644b333432437dbfdb8ada39
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `frame`:** The backend-neutral UI frame delta.

**Parameter `viewport`:** Optional explicit destination viewport rectangle. Defaults to `(0, 0, surface.width, surface.height)`.

**Parameter `color`:** Optional RGBA color and alpha multiplier. Defaults to `F:Inno.Core.Mathematics.Color.WHITE`.

## Returns

The published submission admitted by the consumer.
