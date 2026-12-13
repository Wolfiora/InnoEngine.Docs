---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.3e1048e7f9923dae66ca726bd985b8d084b3e649e3d53621f051b193ba08de26
symbol: engine:Inno.Rendering.Runtime:M:Inno.Rendering.Runtime.RenderRuntime.#ctor(Inno.Extensibility.Types.TypeCatalog,Inno.Rendering.IRenderDevice,Inno.Core.Diagnostics.IDiagnosticReporter,System.Collections.Generic.IEnumerable{Inno.Rendering.IRenderFrameGraphContributor},Inno.Rendering.Runtime.IRenderTargetArtifactProvider,System.Func{Inno.References.ContentReadScope},System.Func{Inno.Rendering.RenderPresentationSize,Inno.Rendering.RenderViewport},Inno.Rendering.Runtime.RenderResourceLimits,System.Func{Inno.Input.InputSnapshot},System.Func{System.Nullable{Inno.Rendering.RenderPresentationSize}},Inno.Rendering.IRenderLayerCompositionProgramProvider,Inno.Rendering.RenderTexture)
title: RenderRuntime.Constructor
kind: api
owners:
- Inno.Rendering.Runtime
apiSurface: source-clr
sourceFingerprint: e3e2a8642eda8fb6fa082e163a5eb636f181b3850e6da0df358e1f7aef1d77cd
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `types`:** The type catalog that owns render extension generations.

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

## Exceptions

**Exception `T:System.ArgumentException`:** The contributor sequence contains a null entry or the same contributor more than once. No rendering generation is registered in this case.
