---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.195a1f480fcce513e537b10e3c50fab7007f4fed1328025a4f54fb47378ddeaa
symbol: engine:Inno.Adapter.Presentation:M:Inno.Adapter.Presentation.IPresentationContext.CaptureViewportInput
title: IPresentationContext.CaptureViewportInput
kind: api
owners:
- Inno.Adapter.Presentation
apiSurface: source-clr
sourceFingerprint: cf506e620d9f6ee019f6bd4ab4f711ce14c2f07c393d96e24b6c11f64348bf70
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Returns

An immutable copied snapshot; omitted images cannot retain input focus.

## Remarks

Call on the presentation owner thread after RenderFrame. Later controls and popups affect this result.
