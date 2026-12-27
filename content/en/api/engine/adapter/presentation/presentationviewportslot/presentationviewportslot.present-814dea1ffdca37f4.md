---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.814dea1ffdca37f4a5805f17c6a84cc34651a2ed030f37bcbe6dd3e46e53bc90
symbol: engine:Inno.Adapter.Presentation:M:Inno.Adapter.Presentation.PresentationViewportSlot.Present(Inno.Adapter.Presentation.PresentationViewportAttachment,System.Int64,System.Func{Inno.Adapter.Presentation.PresentationViewportAttachment,System.Boolean},System.Boolean)
title: PresentationViewportSlot.Present
kind: api
owners:
- Inno.Adapter.Presentation
apiSurface: source-clr
sourceFingerprint: 389502025437d4a7152e49bad95f1f0f22ffebf3bc32291c39b6138f390caae4
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `candidate`:** The logical viewport for the acknowledged frame.

**Parameter `frame`:** The nonnegative frame number within that generation.

**Parameter `install`:** Attempts to install the attachment. Returns false while the replacement is not ready.

**Parameter `requireInstall`:** Installs again if the presentation host was replaced without changing the logical layout.

## Returns

Whether this layout is current after the call.
