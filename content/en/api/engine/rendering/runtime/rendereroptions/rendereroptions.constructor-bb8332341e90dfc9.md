---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.bb8332341e90dfc96c1cdb9c02a97d08af6305b1ef131db4a324b70f51f6c8af
symbol: engine:Inno.Rendering.Runtime:M:Inno.Rendering.Runtime.RendererOptions.#ctor(Inno.Rendering.IRenderDevice,Inno.Core.Diagnostics.IDiagnosticReporter,System.Collections.Generic.IEnumerable{Inno.Rendering.IRenderFrameGraphContributor},Inno.Rendering.Runtime.IRenderTargetArtifactProvider,System.Func{Inno.References.ContentReadScope},System.Func{Inno.Rendering.RenderPresentationSize,Inno.Rendering.RenderViewport},Inno.Rendering.Runtime.RenderResourceLimits,System.Func{Inno.Input.InputSnapshot},System.Func{System.Nullable{Inno.Rendering.RenderPresentationSize}},Inno.Rendering.IRenderLayerCompositionProgramProvider,Inno.Rendering.RenderTexture)
title: RendererOptions.Constructor
kind: api
owners:
- Inno.Rendering.Runtime
apiSurface: source-clr
sourceFingerprint: b5613c96325f4596d2bc94fd3345abf6806bb3f162631c091d37fcd5f35c2b1f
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
