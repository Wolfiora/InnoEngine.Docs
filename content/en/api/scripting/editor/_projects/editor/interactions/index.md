---
uid: api.directory.scripting.editor._projects.editor.interactions
title: "Interactions"
kind: landing
owners: []
---

# Interactions

Find types in this project category. Each type links to its exact declarations and member contracts.

## Types

| Type | Purpose |
| --- | --- |
| [EditorActionAvailability](../../../editoractionavailability/index.md) | Reports a read-only action check; availability never means an operation has executed. |
| [EditorActionDescriptor](../../../editoractiondescriptor/index.md) | Describes one action contribution using neutral metadata safe to retain after plugin retirement. |
| [EditorActionPresentation](../../../editoractionpresentation/index.md) | Describes how presentation clients display an editor action. Presentation never authorizes or refuses execution. |
| [EditorActionRequest](../../../editoractionrequest/index.md) | Owns an explicit action request without retaining live targets, arguments or plugin types. |
| [EditorActionStatus](../../../editoractionstatus/index.md) | Classifies an editor operation independently of its visual presentation. |
| [EditorActionValueContract](../../../editoractionvaluecontract/index.md) | Captures one parameter declaration as immutable values that remain readable after plugin retirement. |
| [EditorActionValueKind](../../../editoractionvaluekind/index.md) | Identifies the neutral shape of a declared action parameter without retaining its CLR type. |
| [EditorActionValueMember](../../../editoractionvaluemember/index.md) | Describes one persistent parameter member using copied neutral metadata. |
| [EditorContext](../../../editorcontext/index.md) | Provides the project, frame and shared capabilities for editor extensions. |
| [EditorDiagnosticSnapshot](../../../editordiagnosticsnapshot/index.md) | Associates one immutable diagnostic with its producer without retaining a sink or plugin instance. |
| [EditorDocumentActionIDs](../../../editordocumentactionids/index.md) | Names document operations shared by presentation, plugins and automation. |
| [EditorDocumentCloseMode](../../../editordocumentclosemode/index.md) | Selects how a dirty document responds to a close request. |
| [EditorDocumentSnapshot](../../../editordocumentsnapshot/index.md) | Captures one open document using immutable identities and values, independently of its provider. |
| [EditorDropPlacement](../../../editordropplacement/index.md) | Describes the requested placement relative to an editor drop target. |
| [EditorDropStatus](../../../editordropstatus/index.md) | Describes whether and how a target accepts the active drag. |
| [EditorDropVisual](../../../editordropvisual/index.md) | Defines the standard visual used for a compatible drop target. |
| [EditorEventKinds](../../../editoreventkinds/index.md) | Names the event families recorded by the built-in Editor features. |
| [EditorEventPage](../../../editoreventpage/index.md) | Describes one page of journal events read after a cursor. |
| [EditorEventRecord](../../../editoreventrecord/index.md) | Describes one retained Editor event in the cursor-ordered journal. |
| [EditorHistoryAvailability](../../../editorhistoryavailability/index.md) | Describes whether a history change can currently move in one direction. |
| [EditorHistoryDirection](../../../editorhistorydirection/index.md) | Identifies the direction in which an editor history change is being applied. |
| [EditorHistoryResult](../../../editorhistoryresult/index.md) | Describes the outcome of applying, undoing, or redoing an editor history operation. |
| [EditorHistorySnapshot](../../../editorhistorysnapshot/index.md) | Captures history availability and entry counts without retaining operations, handlers or payloads. |
| [EditorModule](../../../editormodule/index.md) | Owns optional shared state and lifecycle for one editor feature. Simple panels and actions do not need a module. |
| [EditorModuleAttribute](../../../editormoduleattribute/index.md) | Registers an editor feature module with a stable identity for automatic discovery. |
| [EditorObjectReference](../../../editorobjectreference/index.md) | Describes a live editor object without retaining its instance or extension generation. |
| [EditorOperationSnapshot](../../../editoroperationsnapshot/index.md) | Captures one pending continuous edit without exposing its History transaction. |
| [EditorPanelModes](../../../editorpanelmodes/index.md) | Identifies the editor modes in which a panel can open its interactive content. |
| [EditorPanelSnapshot](../../../editorpanelsnapshot/index.md) | Captures a panel&#39;s declaration and visibility without retaining its instance or plugin generation. |
| [EditorPlanarNavigation](../../../editorplanarnavigation/index.md) | Shares captured planar gestures and mouse-anchored zoom math between scene and graph canvases. |
| [EditorPropertyDrawer](../../../editorpropertydrawer/index.md) | Defines a custom Inspector field using the shared Editor controls and action contracts. |
| [EditorPropertyDrawerAttribute](../../../editorpropertydrawerattribute/index.md) | Registers a custom Inspector field for one exact target type and property. |
| [EditorQueryDescriptor](../../../editorquerydescriptor/index.md) | Describes one declared query in the active catalog generation. |
| [EditorQueryRequest](../../../editorqueryrequest/index.md) | Requests one declared query with explicit targets, an optional JSON argument and a bounded page. |
| [EditorSceneCancelReason](../../../editorscenecancelreason/index.md) | Identifies the event retiring transient Scene viewport state. |
| [EditorSceneCommand](../../../editorscenecommand/index.md) | Describes a toolbar command targeting the shared Editor action router. |
| [EditorSceneInput](../../../editorsceneinput/index.md) | A platform-neutral input sample delivered to a Scene viewport. |
| [EditorSceneInputPhase](../../../editorsceneinputphase/index.md) | Identifies an input event delivered by the Scene viewport. |
| [EditorSceneInputResult](../../../editorsceneinputresult/index.md) | Describes how a Scene input event was handled. |
| [EditorSceneOverlayLine](../../../editorsceneoverlayline/index.md) | Describes one line segment in the viewport overlay. |
| [EditorScenePointerButtons](../../../editorscenepointerbuttons/index.md) | Identifies the buttons pressed in a viewport pointer sample. |
| [EditorScenePointerDevice](../../../editorscenepointerdevice/index.md) | Identifies a viewport pointer&#39;s device. |
| [EditorSceneViewPlan](../../../editorsceneviewplan/index.md) | Describes the selected mode&#39;s output and viewport chrome. |
| [EditorSceneViewSample](../../../editorsceneviewsample/index.md) | Describes the current Scene viewport frame. |
| [EditorSelectionRange](../../../editorselectionrange/index.md) | Describes a range in the explicit ordered targets supplied to editor/select-range. |
| [EditorValidationResult](../../../editorvalidationresult/index.md) | Describes whether a requested editor operation is valid and carries a diagnostic when it is rejected. |
| [EditorViewportCursor](../../../editorviewportcursor/index.md) | Selects a presentation-independent cursor requested by a viewport tool. |
| [EditorViewportPointerEvent](../../../editorviewportpointerevent/index.md) | Contains one immutable viewport pointer sample in screen and world coordinates. |
| [EditorViewportPointerPhase](../../../editorviewportpointerphase/index.md) | Selects the lifecycle phase of one viewport pointer sample. |
| [EditorViewportShortcut](../../../editorviewportshortcut/index.md) | Contains one presentation-independent shortcut sample for a focused viewport tool. |
| [IEditorModules](../../../ieditormodules/index.md) | Resolves modules in the editor generation serving the current lifecycle callback. |

