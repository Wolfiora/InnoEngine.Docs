---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.bb29fa159e14bb5553505563ad8bc0662c091e3bb652959a66742c2228776f6a
symbol: engine:Inno.Rendering.Runtime:T:Inno.Rendering.Runtime.RendererOptions
title: RendererOptions
kind: api
owners:
- Inno.Rendering.Runtime
apiSurface: source-clr
sourceFingerprint: 73c3a8adc66f7406a61656c10a9a62be8fbcf2fe2f2c5550980e7384d6d34f36
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `device`:** Active backend-neutral device.

**Parameter `diagnostics`:** Owner-bound structured diagnostic producer.

**Parameter `contributors`:** Optional frame-final contributors.

**Parameter `targetArtifacts`:** Provider of immutable target artifacts. Editor hosts may provide an asynchronous authoring-backed implementation, while Player hosts provide a source-free deployment implementation.

**Parameter `contentScopeProvider`:** Optional host callback that supplies explicit current-frame content without coupling Rendering to Scene or documents.

**Parameter `primaryPresentationViewportProvider`:** Optional host callback that selects the content region within the primary presentation surface. The complete surface is used when omitted.

**Parameter `resourceLimits`:** Finite native cache and asynchronous readback limits; omitted values use the engine defaults.

**Parameter `inputSnapshotProvider`:** Optional host callback that reads the completed session input snapshot when output is collected.

**Parameter `primaryInputSurfaceSizeProvider`:** Optional logical input extent used for pointer scaling; returns null while input has no surface.

**Parameter `compositionProgramProvider`:** Backend-specific program provider used when the host composites multiple render layers.

**Parameter `modelOutputTarget`:** Optional persistent color target for the host's model output. The host controls its extent at frame boundaries. When omitted, models use the device's primary presentation surface.
