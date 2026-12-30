---
uid: api.directory.engine.editor.rendering
title: "Rendering"
kind: landing
owners: []
---

# Rendering

Find types in this project category. Each type links to its exact declarations and member contracts.

## Types

| Type | Purpose |
| --- | --- |
| [EditorDocumentRenderResult](editordocumentrenderresult/index.md) | Describes an isolated viewport submission. A retained image without a matching view is display-only. |
| [EditorDocumentRenderState](editordocumentrenderstate/index.md) | Describes availability of an isolated document view. |
| [EditorDocumentView](editordocumentview/index.md) | Exchanges camera settings and image-local interaction data without retaining an extension or scene object. |
| [EditorExecutionViewport](editorexecutionviewport/index.md) | Resolves viewport contributors inside their execution generation, without exposing Editor documents. |
| [EditorGizmoContext](editorgizmocontext/index.md) | Provides scene content and selection for transient Editor gizmos. |
| [EditorGizmoFrame](editorgizmoframe/index.md) | Holds the transient gizmo primitives for one Scene viewport frame. |
| [EditorGizmoIcon](editorgizmoicon/index.md) | One selectable Editor icon. |
| [EditorGizmoLine](editorgizmoline/index.md) | One non-interactive Editor line. |
| [EditorGizmoProvider](editorgizmoprovider/index.md) | Contributes Editor-only icons and bounds without modifying a rendering model. |
| [EditorGizmoProviderExtensionAttribute](editorgizmoproviderextensionattribute/index.md) | Marks one reloadable Editor gizmo provider. |
| [EditorPreviewHandle](editorpreviewhandle/index.md) | Identifies one preview texture owned by a specific rendering-device generation. |
| [EditorRenderingModule](editorrenderingmodule/index.md) | Composes reloadable rendering-model contributors while retaining only opaque presentation outputs. |
| [EditorRenderTargetArtifactProvider](editorrendertargetartifactprovider/index.md) | Produces target-specific render artifacts from imported authoring assets without exposing source access to the backend-neutral render runtime. |
| [EditorShaderArtifactValidationSnapshot](editorshaderartifactvalidationsnapshot/index.md) | Contains active-device validation state for one immutable Editor shader candidate. |
| [EditorShaderCompilation](editorshadercompilation/index.md) | Schedules Editor shader compilation for the active device without exposing native handles to authoring panels. |
| [EditorShaderCompilationSnapshot](editorshadercompilationsnapshot/index.md) | Contains detached compiler state without retaining assets, tasks or extension instances. |
| [EditorShaderCompilationState](editorshadercompilationstate/index.md) | Identifies native compilation state independently of document persistence. |
| [EditorShaderDraftCompilationSnapshot](editorshaderdraftcompilationsnapshot/index.md) | Contains a preview-only immutable candidate, never registered as a canonical asset artifact. |
| [EditorViewportComposition](editorviewportcomposition/index.md) | Describes a complete ordered set of rendering-model layers targeting one Editor viewport. |
| [EditorViewportContext](editorviewportcontext/index.md) | Supplies frame-only Editor interaction and output dimensions to a contributor. |
| [EditorViewportContribution](editorviewportcontribution/index.md) | Returns one rendering-model contribution without exposing a GPU backend. |
| [EditorViewportContributor](editorviewportcontributor/index.md) | Contributes one rendering model while the host owns viewport composition, targets, and presentation. |
| [EditorViewportContributorExtensionAttribute](editorviewportcontributorextensionattribute/index.md) | Marks a reloadable rendering-model contributor for one Editor viewport purpose. |
| [EditorViewportControl](editorviewportcontrol/index.md) | Describes a selectable tool that routes a completed gesture to a detached element or asset editor. |
| [EditorViewportFocusBounds](editorviewportfocusbounds/index.md) | Describes a world-space sphere that can be framed by host navigation. |
| [EditorViewportKindID](editorviewportkindid/index.md) | Identifies one open Editor viewport purpose without prescribing rendering semantics. |
| [EditorViewportLayer](editorviewportlayer/index.md) | Describes one model-neutral layer in an Editor viewport composition. |
| [EditorViewportManipulationPlane](editorviewportmanipulationplane/index.md) | Selects whether transform handles use all axes or a contributor-declared planar orientation. |
| [EditorViewportManipulationSpace](editorviewportmanipulationspace/index.md) | Describes the exact backend-neutral view and projection used to draw a viewport so host tools can manipulate selected scene transforms without knowing the controller&#39;s camera model. |
| [EditorViewportNavigation](editorviewportnavigation/index.md) | Applies presentation-independent camera operations to a viewport&#39;s navigation state. |
| [EditorViewportNavigationCapabilities](editorviewportnavigationcapabilities/index.md) | Declares navigation operations supported by one viewport interaction controller. |
| [EditorViewportNavigationMode](editorviewportnavigationmode/index.md) | Identifies the active interaction model without prescribing a rendering camera type. |
| [EditorViewportNavigationProfile](editorviewportnavigationprofile/index.md) | Describes how the host may navigate one provider-owned viewport without exposing the provider&#39;s camera model. |
| [EditorViewportNavigationProfileID](editorviewportnavigationprofileid/index.md) | Identifies a provider-defined navigation profile across reload generations. |
| [EditorViewportNavigationState](editorviewportnavigationstate/index.md) | Stores rendering-model-neutral navigation state for one Editor viewport across provider reloads. |
| [EditorViewportOutput](editorviewportoutput/index.md) | Identifies a renderer-owned editor viewport image without requiring a presentation surface. |
| [EditorViewportPickRegion](editorviewportpickregion/index.md) | Describes a selectable rectangle and the mapping from normalized Scene image coordinates. The default mapping uses normalized image coordinates directly. |
| [EditorViewportPointerContext](editorviewportpointercontext/index.md) | Supplies normalized pointer interaction over one rendered viewport. |
| [EditorViewportPresentation](editorviewportpresentation/index.md) | Describes host-selected presentation preferences without prescribing rendering behavior. |
| [EditorViewportProjection](editorviewportprojection/index.md) | Identifies the projection family represented by neutral Editor viewport navigation state. |
| [EditorViewportReadback](editorviewportreadback/index.md) | Identifies the rendered viewport frame copied to CPU memory. |
| [IEditorDocumentRenderer](ieditordocumentrenderer/index.md) | Supplies detached views from the isolated generation that owns the document&#39;s rendering model. |
| [IEditorGizmoSink](ieditorgizmosink/index.md) | Receives transient world-space gizmo geometry from independent Editor extensions. |
| [IEditorPreviewService](ieditorpreviewservice/index.md) | Provides one shared preview texture bridge for browsers, inspectors, and document canvases. |
| [IEditorRenderingHost](ieditorrenderinghost/index.md) | Bridges editor extensions to a host-owned render request sink and opaque texture presenter. |
| [IEditorShaderArtifactValidator](ieditorshaderartifactvalidator/index.md) | Queues immutable shader candidates for validation at the active device&#39;s next frame safety point. |
| [IRenderGraphCapture](irendergraphcapture/index.md) | Optional Editor rendering host capability for inspecting the next compiled frame. |
| [PipelineActionIDs](pipelineactionids/index.md) | Identifies the rendering Pipeline feature&#39;s presentation-independent editing actions. |
| [PipelineDocuments](pipelinedocuments/index.md) | Edits Pipeline sources and typed extension settings without changing canonical rendering assets before Save. |
| [RenderGraphActionIDs](rendergraphactionids/index.md) | Identifies render graph operations independent of the workspace presentation. |

