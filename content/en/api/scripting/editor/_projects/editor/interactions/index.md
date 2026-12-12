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
| [EditorAction](../../../editoraction-d5ec40872490/index.md) | Defines one automatically discovered operation. Client-owned edits group successive calls into one history transaction. |
| [EditorAction&lt;TTarget, TArgument&gt;](../../../editoraction-59a990be6ea3/index.md) | Defines a target action that requires one strongly typed command argument. |
| [EditorAction&lt;TTarget&gt;](../../../editoraction-69e90c0fd312/index.md) | Defines a discoverable action whose target must be assignable to a specific reference type. |
| [EditorActionArgumentContext&lt;TArgument&gt;](../../../editoractionargumentcontext/index.md) | Provides a strongly typed action argument to a targetless editor action. |
| [EditorActionAttribute](../../../editoractionattribute/index.md) | Registers an editor action for automatic discovery and dispatch. |
| [EditorActionAvailability](../../../editoractionavailability/index.md) | Reports a read-only action check; availability never means an operation has executed. |
| [EditorActionClient](../../../editoractionclient/index.md) | Owns one caller&#39;s access to shared actions and reversible multi-request editing operations. |
| [EditorActionClientRetiringEvent](../../../editoractionclientretiringevent/index.md) | Requests synchronous retirement of a client&#39;s feature-owned activities on the workspace owner thread. |
| [EditorActionCompletedEvent](../../../editoractioncompletedevent/index.md) | Reports successful action completion on the workspace owner thread. |
| [EditorActionContext](../../../editoractioncontext-c36fa14b65cf/index.md) | Provides contextual state to an editor action. |
| [EditorActionContext&lt;TTarget, TArgument&gt;](../../../editoractioncontext-3fb4344512aa/index.md) | Provides a strongly typed target and action argument to an editor action. |
| [EditorActionContext&lt;TTarget&gt;](../../../editoractioncontext-d87af1c41c85/index.md) | Provides a strongly typed target to an editor action implementation. |
| [EditorActionDescriptor](../../../editoractiondescriptor/index.md) | Describes one action contribution using neutral metadata safe to retain after plugin retirement. |
| [EditorActionPresentation](../../../editoractionpresentation/index.md) | Describes how presentation clients display an editor action. Presentation never authorizes or refuses execution. |
| [EditorActionRequest](../../../editoractionrequest/index.md) | Owns an explicit action request without retaining live targets, arguments or plugin types. |
| [EditorActionResult](../../../editoractionresult/index.md) | Reports an operation&#39;s outcome using immutable values that do not retain plugin objects. |
| [EditorActionStatus](../../../editoractionstatus/index.md) | Classifies an editor operation independently of its visual presentation. |
| [EditorActionValueContract](../../../editoractionvaluecontract/index.md) | Captures one parameter declaration as immutable values that remain readable after plugin retirement. |
| [EditorActionValueKind](../../../editoractionvaluekind/index.md) | Identifies the neutral shape of a declared action parameter without retaining its CLR type. |
| [EditorActionValueMember](../../../editoractionvaluemember/index.md) | Describes one persistent parameter member using copied neutral metadata. |
| [EditorArgumentAction&lt;TArgument&gt;](../../../editorargumentaction/index.md) | Defines an editor action whose explicit argument supplies its input independently of a menu target. |
| [EditorContentModal](../../../editorcontentmodal/index.md) | Defines a blocking modal whose content uses the active Editor&#39;s controls and theme. |
| [EditorContentPanel](../../../editorcontentpanel/index.md) | Defines a script panel whose content is presented with the active Editor&#39;s controls and theme. |
| [EditorContext](../../../editorcontext/index.md) | Provides the project, frame and shared capabilities for editor extensions. |
| [EditorDiagnosticSnapshot](../../../editordiagnosticsnapshot/index.md) | Associates one immutable diagnostic with its producer without retaining a sink or plugin instance. |
| [EditorDocumentActionIDs](../../../editordocumentactionids/index.md) | Names document operations shared by presentation, plugins and automation. |
| [EditorDocumentCloseMode](../../../editordocumentclosemode/index.md) | Selects how a dirty document responds to a close request. |
| [EditorDocumentContext](../../../editordocumentcontext/index.md) | Stores only stable, reload-safe document identity and provider-owned draft parameters. |
| [EditorDocumentProvider](../../../editordocumentprovider/index.md) | Implements one reloadable asset-document kind without owning presentation or source identity. |
| [EditorDocumentSnapshot](../../../editordocumentsnapshot/index.md) | Captures one open document using immutable identities and values, independently of its provider. |
| [EditorDragContext](../../../editordragcontext/index.md) | Provides contextual state while beginning an editor drag. |
| [EditorDragData](../../../editordragdata/index.md) | Contains the transient identity and preview label for one editor drag operation. |
| [EditorDrop](../../../editordrop-e7bff6ba0d1f/index.md) | Defines one discoverable typed editor drop operation. |
| [EditorDrop&lt;TSource, TTarget&gt;](../../../editordrop-f4e5351ef416/index.md) | Defines a typed drop operation for one managed source and target pair. |
| [EditorDropAttribute](../../../editordropattribute/index.md) | Registers a typed editor drop handler for an optional exact area. |
| [EditorDropContext](../../../editordropcontext-3e1637ac9ef8/index.md) | Provides contextual state to an editor drop handler. |
| [EditorDropContext&lt;TSource, TTarget&gt;](../../../editordropcontext-1c53e8dc8ef6/index.md) | Provides strongly typed source and target values to a drop operation. |
| [EditorDropPlacement](../../../editordropplacement/index.md) | Describes the requested placement relative to an editor drop target. |
| [EditorDropResult](../../../editordropresult/index.md) | Describes the observable result of a completed editor drop. |
| [EditorDropStatus](../../../editordropstatus/index.md) | Describes whether and how a target accepts the active drag. |
| [EditorDropVisual](../../../editordropvisual/index.md) | Defines the standard visual used for a compatible drop target. |
| [EditorEditGesture](../../../editoreditgesture/index.md) | Owns a continuous presentation gesture through the same client protocol used by external action callers. |
| [EditorEventKinds](../../../editoreventkinds/index.md) | Names the event families recorded by the built-in Editor features. |
| [EditorEventPage](../../../editoreventpage/index.md) | Describes one page of journal events read after a cursor. |
| [EditorEventRecord](../../../editoreventrecord/index.md) | Describes one retained Editor event in the cursor-ordered journal. |
| [EditorHistoryAvailability](../../../editorhistoryavailability/index.md) | Describes whether a history change can currently move in one direction. |
| [EditorHistoryChange](../../../editorhistorychange/index.md) | Describes one neutral reload-safe mutation interpreted by an attribute-discovered history handler. |
| [EditorHistoryContext](../../../editorhistorycontext/index.md) | Provides current-generation editor services to a history change handler. |
| [EditorHistoryDirection](../../../editorhistorydirection/index.md) | Identifies the direction in which an editor history change is being applied. |
| [EditorHistoryHandler](../../../editorhistoryhandler/index.md) | Interprets neutral editor history payloads for one current-generation feature protocol. |
| [EditorHistoryHandlerAttribute](../../../editorhistoryhandlerattribute/index.md) | Registers a stateless editor history handler for one stable change protocol. |
| [EditorHistoryPayload](../../../editorhistorypayload/index.md) | Owns immutable neutral bytes used by a reload-safe editor history change. |
| [EditorHistoryResult](../../../editorhistoryresult/index.md) | Describes the outcome of applying, undoing, or redoing an editor history operation. |
| [EditorHistorySnapshot](../../../editorhistorysnapshot/index.md) | Captures history availability and entry counts without retaining operations, handlers or payloads. |
| [EditorHistoryTransaction](../../../editorhistorytransaction/index.md) | Collects several history operations into one atomic undo and redo entry. |
| [EditorInspector](../../../editorinspector/index.md) | Defines a replacement body for an editable object or component Inspector. |
| [EditorInspectorAttribute](../../../editorinspectorattribute/index.md) | Registers a custom Inspector body for a type. |
| [EditorInspectorTarget](../../../editorinspectortarget/index.md) | Describes the single selection whose Inspector content is being built. |
| [EditorInteraction](../../../editorinteraction/index.md) | Provides a fluent handle that borrows an optional target for a synchronous interaction request. |
| [EditorMenuAttribute](../../../editormenuattribute/index.md) | Places an editor action at an arbitrary path on a menu surface. |
| [EditorMenuBuilder](../../../editormenubuilder/index.md) | Collects dynamic menu item placements. |
| [EditorMenuContext](../../../editormenucontext/index.md) | Provides contextual state while constructing an editor menu. |
| [EditorMenuItem](../../../editormenuitem/index.md) | Represents one immutable contextual menu node. |
| [EditorMenuModel](../../../editormenumodel/index.md) | Contains a complete immutable menu tree. |
| [EditorMenuSource](../../../editormenusource/index.md) | Contributes dynamic entries to one or more editor menu surfaces. |
| [EditorMenuSourceAttribute](../../../editormenusourceattribute/index.md) | Registers a dynamic editor menu source. |
| [EditorModal](../../../editormodal/index.md) | Defines non-dockable modal editor content. |
| [EditorModalAttribute](../../../editormodalattribute/index.md) | Registers a centered editor modal for automatic discovery. |
| [EditorModule](../../../editormodule/index.md) | Owns optional shared state and lifecycle for one editor feature. Simple panels and actions do not need a module. |
| [EditorModuleAttribute](../../../editormoduleattribute/index.md) | Registers an editor feature module with a stable identity for automatic discovery. |
| [EditorObjectReference](../../../editorobjectreference/index.md) | Describes a live editor object without retaining its instance or extension generation. |
| [EditorOperationSnapshot](../../../editoroperationsnapshot/index.md) | Captures one pending continuous edit without exposing its History transaction. |
| [EditorPanel](../../../editorpanel/index.md) | Base class for editor panel implementations. |
| [EditorPanelAttribute](../../../editorpanelattribute/index.md) | Registers an editor panel for automatic discovery. |
| [EditorPanelContent](../../../editorpanelcontent/index.md) | Describes the controls for one visible interval of a script view. |
| [EditorPanelSnapshot](../../../editorpanelsnapshot/index.md) | Captures a panel&#39;s declaration and visibility without retaining its instance or plugin generation. |
| [EditorPlanarNavigation](../../../editorplanarnavigation/index.md) | Shares captured planar gestures and mouse-anchored zoom math between scene and graph canvases. |
| [EditorPropertyDrawer](../../../editorpropertydrawer/index.md) | Defines a custom Inspector field using the shared Editor controls and action contracts. |
| [EditorPropertyDrawerAttribute](../../../editorpropertydrawerattribute/index.md) | Registers a custom Inspector field for one exact target type and property. |
| [EditorQuery](../../../editorquery-c3e9f798e921/index.md) | Base contract for read-only Editor queries declared with T:InnoEditor.Interactions.EditorQueryAttribute. |
| [EditorQuery&lt;TArgument, TResult&gt;](../../../editorquery-d0579665122f/index.md) | Base class for a query with a declared argument decoded through the shared Editor value contracts. |
| [EditorQuery&lt;TResult&gt;](../../../editorquery-d9a937600001/index.md) | Base class for a query without an argument. |
| [EditorQueryAttribute](../../../editorqueryattribute/index.md) | Declares a read-only Editor query that UI, plugins and automation discover through the active extension catalog. |
| [EditorQueryContext](../../../editorquerycontext-50e241389e25/index.md) | Describes one read-only query invocation on the Editor owner thread. |
| [EditorQueryContext&lt;TArgument&gt;](../../../editorquerycontext-336dd7f6feeb/index.md) | Describes one query invocation with its decoded argument. |
| [EditorQueryDescriptor](../../../editorquerydescriptor/index.md) | Describes one declared query in the active catalog generation. |
| [EditorQueryRequest](../../../editorqueryrequest/index.md) | Requests one declared query with explicit targets, an optional JSON argument and a bounded page. |
| [EditorQueryResult](../../../editorqueryresult/index.md) | Holds a query snapshot or the structured reason it could not be captured. |
| [EditorRuntime](../../../editorruntime/index.md) | Defines the presentation-independent lifecycle of an editor runtime. |
| [EditorSceneCancelReason](../../../editorscenecancelreason/index.md) | Identifies the event retiring transient Scene viewport state. |
| [EditorSceneCommand](../../../editorscenecommand/index.md) | Describes a toolbar command targeting the shared Editor action router. |
| [EditorSceneGesture](../../../editorscenegesture/index.md) | Applies Editor actions through the one History gesture owned by a Scene viewport. |
| [EditorSceneInput](../../../editorsceneinput/index.md) | A platform-neutral input sample delivered to a Scene viewport. |
| [EditorSceneInputPhase](../../../editorsceneinputphase/index.md) | Identifies an input event delivered by the Scene viewport. |
| [EditorSceneInputResult](../../../editorsceneinputresult/index.md) | Describes how a Scene input event was handled. |
| [EditorSceneModeAffinityContext](../../../editorscenemodeaffinitycontext/index.md) | Provides a synchronous query of the active scene&#39;s component types for mode resolution. |
| [EditorSceneModeAttribute](../../../editorscenemodeattribute/index.md) | Registers an editor extension as a Scene mode. |
| [EditorSceneModeContext](../../../editorscenemodecontext/index.md) | Provides the shared services and identity of one Scene viewport. |
| [EditorSceneOverlayLine](../../../editorsceneoverlayline/index.md) | Describes one line segment in the viewport overlay. |
| [EditorScenePointerButtons](../../../editorscenepointerbuttons/index.md) | Identifies the buttons pressed in a viewport pointer sample. |
| [EditorScenePointerDevice](../../../editorscenepointerdevice/index.md) | Identifies a viewport pointer&#39;s device. |
| [EditorSceneToolAttribute](../../../editorscenetoolattribute/index.md) | Registers an editor extension as a Scene tool. |
| [EditorSceneToolContext](../../../editorscenetoolcontext/index.md) | Provides a tool with the shared viewport identity, selection and reversible edits. |
| [EditorSceneViewPlan](../../../editorsceneviewplan/index.md) | Describes the selected mode&#39;s output and viewport chrome. |
| [EditorSceneViewSample](../../../editorsceneviewsample/index.md) | Describes the current Scene viewport frame. |
| [EditorSelectionRange](../../../editorselectionrange/index.md) | Describes a range in the explicit ordered targets supplied to editor/select-range. |
| [EditorSelectionSnapshot](../../../editorselectionsnapshot/index.md) | Captures ordered selection identities without retaining any domain object or extension instance. |
| [EditorSelectionState](../../../editorselectionstate/index.md) | Owns ordered transient selection through domain-qualified identities instead of retaining live objects. |
| [EditorShortcutArguments](../../../editorshortcutarguments/index.md) | Captures explicit action input from a focused presentation surface without implementing the editing operation. |
| [EditorShortcutAttribute](../../../editorshortcutattribute/index.md) | Associates an editor action with a keyboard shortcut. |
| [EditorShortcutContext](../../../editorshortcutcontext/index.md) | Borrows the focused area&#39;s explicit targets while a presentation binding captures action input. |
| [EditorState](../../../editorstate/index.md) | Provides the serialization-neutral parameter used to capture or restore one editor extension&#39;s project state. |
| [EditorStatistics](../../../editorstatistics/index.md) | Exchanges frame-scoped, reload-safe statistics between independent editor features and viewers. |
| [EditorTextLanguageAttribute](../../../editortextlanguageattribute/index.md) | Registers an Editor text language provider in the active extension generation. |
| [EditorToolbarIcon](../../../editortoolbaricon/index.md) | Identifies a presentation-independent symbol for an editor toolbar command. |
| [EditorToolbarItem](../../../editortoolbaritem/index.md) | Describes one resolved toolbar command. |
| [EditorToolbarItemAttribute](../../../editortoolbaritemattribute/index.md) | Places an editor action on a compact toolbar surface. |
| [EditorToolbarModel](../../../editortoolbarmodel/index.md) | Contains an immutable resolved toolbar for one interaction area. |
| [EditorValidationResult](../../../editorvalidationresult/index.md) | Describes whether a requested editor operation is valid and carries a diagnostic when it is rejected. |
| [EditorViewportCursor](../../../editorviewportcursor/index.md) | Selects a presentation-independent cursor requested by a viewport tool. |
| [EditorViewportPointerEvent](../../../editorviewportpointerevent/index.md) | Contains one immutable viewport pointer sample in screen and world coordinates. |
| [EditorViewportPointerPhase](../../../editorviewportpointerphase/index.md) | Selects the lifecycle phase of one viewport pointer sample. |
| [EditorViewportShortcut](../../../editorviewportshortcut/index.md) | Contains one presentation-independent shortcut sample for a focused viewport tool. |
| [EditorViewportTool](../../../editorviewporttool/index.md) | Defines one presentation-independent, reloadable viewport editing tool. |
| [EditorViewportToolContext](../../../editorviewporttoolcontext/index.md) | Coordinates pointer capture, transforms, and one history transaction for a viewport gesture. |
| [EditorViewportToolSession](../../../editorviewporttoolsession/index.md) | Routes focused viewport input to one active tool while enforcing pointer-capture ownership. |
| [HotKeyGesture](../../../hotkeygesture/index.md) | Describes one keyboard gesture used to invoke an editor command. |
| [IEditorActions](../../../ieditoractions/index.md) | Exposes the existing Editor action catalog and owner-thread execution independently of presentation. |
| [IEditorDocumentService](../../../ieditordocumentservice/index.md) | Owns single-instance editor documents independently from reloadable providers and presentation. |
| [IEditorEvents](../../../ieditorevents/index.md) | Reads and appends the bounded, cursor-ordered Editor event journal. |
| [IEditorHistory](../../../ieditorhistory/index.md) | Exposes reload-safe Undo and Redo operations based exclusively on neutral history changes. |
| [IEditorModules](../../../ieditormodules/index.md) | Resolves started modules in the editor generation serving the current lifecycle callback. |
| [IEditorPanelReloadState](../../../ieditorpanelreloadstate/index.md) | Optionally migrates presentation-neutral panel state across assembly reloads. |
| [IEditorQueries](../../../ieditorqueries/index.md) | Captures read-only Editor state on its owner thread without opening transactions or presentation surfaces. |
| [IEditorSceneMode](../../../ieditorscenemode/index.md) | Supplies an editing model for a Scene viewport. |
| [IEditorSceneModeAffinity](../../../ieditorscenemodeaffinity/index.md) | Optionally declares which active scene content a registered mode is suited to edit. |
| [IEditorSceneModeSession](../../../ieditorscenemodesession/index.md) | Owns one viewport&#39;s active Scene mode state. |
| [IEditorSceneTool](../../../ieditorscenetool/index.md) | Supplies an optional editing tool for a Scene mode. |
| [IEditorSceneToolSession](../../../ieditorscenetoolsession/index.md) | Owns one viewport&#39;s active Scene tool state. |
| [IEditorViewportCoordinateConverter](../../../ieditorviewportcoordinateconverter/index.md) | Converts coordinates for one viewport camera without exposing its presentation backend. |

