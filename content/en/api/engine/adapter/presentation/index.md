---
uid: api.directory.engine.adapter.presentation
title: "Presentation"
kind: landing
owners: []
---

# Presentation

Find types in this project category. Each type links to its exact declarations and member contracts.

## Types

| Type | Purpose |
| --- | --- |
| [ExecutionPresentationDevice](executionpresentationdevice/index.md) | Binds one worker&#39;s renderer to its independently owned presentation outputs. |
| [ExecutionPresentationOutput](executionpresentationoutput/index.md) | Owns an execution output&#39;s drawable and the handoff after rendering, on the worker thread. |
| [IAuthoringAdapterCatalog](iauthoringadaptercatalog/index.md) | Extends the runtime adapter catalog with tooling and presentation factories required by authoring products. |
| [IPresentationBackendFactory](ipresentationbackendfactory/index.md) | Creates host presentation contexts from explicit backend selections. |
| [IPresentationContext](ipresentationcontext/index.md) | Defines the backend-neutral lifecycle used by a graphical composition host. |
| [PresentationBackendCatalog](presentationbackendcatalog/index.md) | Resolves presentation providers from one immutable, composition-owned registration snapshot. |
| [PresentationBackendID](presentationbackendid/index.md) | Identifies a presentation implementation without closing the set of supported backends. |
| [PresentationBackendOptions](presentationbackendoptions/index.md) | Collects the validated presentation backend options values that configure one owned operation. |
| [PresentationBackendProvider](presentationbackendprovider/index.md) | Describes an explicitly composed host presentation implementation and its creation boundary. |
| [PresentationFeatures](presentationfeatures/index.md) | Describes optional capabilities requested from a host presentation backend. |
| [PresentationFrame](presentationframe/index.md) | Identifies the last image transferred to one presentation output without borrowing its resources. |
| [PresentationOutputAddress](presentationoutputaddress/index.md) | Identifies one logical presentation output within its owning execution session. |
| [PresentationTextureHandle](presentationtexturehandle/index.md) | Identifies a renderer-owned texture through an opaque host-presentation token. |
| [PresentationTransfer](presentationtransfer/index.md) | Describes a single external image offer or the combinations accepted by a receiver. Adapter identifiers are scoped to the transport. No native resource is transferred here. |
| [PresentationTransferFeatures](presentationtransferfeatures/index.md) | Describes external image capabilities without exposing platform handles. |
| [PresentationViewportAttachment](presentationviewportattachment/index.md) | Describes a worker&#39;s viewport in logical coordinates relative to the containing window. |
| [PresentationViewportInput](presentationviewportinput/index.md) | Copies one interactive image&#39;s final presentation state without retaining backend controls. |
| [PresentationViewportSlot](presentationviewportslot/index.md) | Serializes publication of a single native viewport on its presentation thread. |

