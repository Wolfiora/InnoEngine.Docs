---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.c6a6824490e9bd7cb906bdce315323afd6186466967b9c7a7a698fd9a9bef67f
symbol: engine:Inno.Adapter.Presentation:T:Inno.Adapter.Presentation.ExecutionPresentationOutput
title: ExecutionPresentationOutput
kind: api
owners:
- Inno.Adapter.Presentation
apiSurface: source-clr
sourceFingerprint: c8b2effc3e278f81c36a1bb6e781d32ed52c6e7d6d4edf36314b9a3354fafcb0
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `prepare`:** Prepares the output for the requested pixel extent before submitting a frame.

**Parameter `complete`:** Returns publication status and the exact stamp sent with a composed image. Native windows return zero for both stamp fields.

**Parameter `acquire`:** Acquires a writable destination for this frame, or an invalid handle when capacity is exhausted. Null selects the device's primary surface.

**Parameter `retire`:** Releases the output before device disposal.
