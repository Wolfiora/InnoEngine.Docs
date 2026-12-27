---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.d479577de2e310db7c848a80317b06c78dd71603da0006f962e20fc892a4e4fb
symbol: engine:Inno.UI.Runtime:M:Inno.UI.Runtime.UICompositionAdapter.CaptureAndSubmit(Inno.UI.UIInputSnapshot,System.Nullable{Inno.Core.Mathematics.Rect},System.Nullable{Inno.Core.Mathematics.Color})
title: UICompositionAdapter.CaptureAndSubmit
kind: api
owners:
- Inno.UI.Runtime
apiSurface: source-clr
sourceFingerprint: 8195738de93593a90571547c9a3050ced45d9df5b6b45e4ea952bc1a9b3102af
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `input`:** The routed viewport-local input snapshot for this frame.

**Parameter `viewport`:** Optional explicit destination viewport rectangle (for example, a letterboxed or multi-view region). When `null`, defaults to `(0, 0, surface.width, surface.height)`.

**Parameter `color`:** Optional RGBA color and alpha multiplier. When `null`, defaults to `F:Inno.Core.Mathematics.Color.WHITE`.

## Returns

The published submission admitted by the consumer.
