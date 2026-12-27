---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.c6066dac562be1bdc707efed2e9908dc2f13f8b17082ffe77328fd49dc933606
symbol: engine:Inno.Adapter.Presentation:M:Inno.Adapter.Presentation.PresentationFrame.#ctor(Inno.Adapter.Presentation.PresentationOutputAddress,System.Int64,System.UInt64,System.UInt64,System.Int32,System.Int32,Inno.Adapter.Presentation.PresentationTransfer)
title: PresentationFrame.Constructor
kind: api
owners:
- Inno.Adapter.Presentation
apiSurface: source-clr
sourceFingerprint: b0f5b59e699e2ec8a1c072be95b2c9514be220e0cb5f191125201d81c3dc7c3b
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `output`:** The session and logical viewport that received the image.

**Parameter `workerGeneration`:** The producer generation within the session.

**Parameter `resourceEpoch`:** The output resource generation within this producer, advanced on replacement.

**Parameter `sequence`:** The image sequence within this producer and output, independent of simulation time.

**Parameter `pixelWidth`:** The transferred image width in physical pixels.

**Parameter `pixelHeight`:** The transferred image height in physical pixels.

**Parameter `transfer`:** The accepted image transfer profile for this output.
