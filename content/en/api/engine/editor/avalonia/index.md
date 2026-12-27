---
uid: api.directory.engine.editor.avalonia
title: "Avalonia"
kind: landing
owners: []
---

# Avalonia

Find types in this project category. Each type links to its exact declarations and member contracts.

## Types

| Type | Purpose |
| --- | --- |
| [AvaloniaEditorDesktop](avaloniaeditordesktop/index.md) | Hosts the Editor on the desktop application&#39;s main thread. |
| [AvaloniaEditorPanel](avaloniaeditorpanel/index.md) | Hosts one Avalonia view per visible interval of an interactive Editor panel. |
| [AvaloniaEditorRuntime](avaloniaeditorruntime/index.md) | Presents an active interaction runtime in an Avalonia workbench. |
| [AvaloniaExecutionSurface](avaloniaexecutionsurface/index.md) | Provides the worker&#39;s primary surface to the platform renderer without creating an input endpoint. |
| [AvaloniaInspectorControls](avaloniainspectorcontrols/index.md) | Creates shared presentation controls for Inspector and Settings content. |
| [AvaloniaPlatformProvider](avaloniaplatformprovider/index.md) | Connects the Editor&#39;s platform session to the Avalonia desktop dispatcher. |
| [AvaloniaPresentationProvider](avaloniapresentationprovider/index.md) | Binds the Editor presentation to the platform window supplied by the Avalonia dispatcher. |
| [AvaloniaPreviewControl](avaloniapreviewcontrol/index.md) | Displays a borrowed preview handle while mounted and visible in an Editor window. |
| [AvaloniaPreviewControls](avaloniapreviewcontrols/index.md) | Creates preview controls for the active Avalonia Editor session. Request this service in an Editor extension constructor and mount its controls in the extension&#39;s view. |
| [AvaloniaScriptPresentationCompiler](avaloniascriptpresentationcompiler/index.md) | Adapts the Avalonia SDK&#39;s resource and XAML compilation tasks to Editor script emission. |
| [AvaloniaSharedImage](avaloniasharedimage/index.md) | Owns one renderer texture whose contents can be transferred to the Avalonia compositor. |
| [AvaloniaStateGraph](avaloniastategraph/index.md) | Displays a state machine in the shared node editor. Callbacks describe edits; the caller owns its document and history. |
| [AvaloniaStateGraphEdge](avaloniastategraphedge/index.md) | Describes a directed transition between two states. |
| [AvaloniaStateGraphNode](avaloniastategraphnode/index.md) | Describes a state to present on the shared graph canvas. |
| [AvaloniaTimeline](avaloniatimeline/index.md) | Displays a frame ruler, playhead and one lane of keys for an editor document. The caller owns playback, document edits and history. |
| [AvaloniaViewPanel&lt;TView&gt;](avaloniaviewpanel/index.md) | Creates an Avalonia control when an Editor panel opens. |
| [AvaloniaViewportComposition](avaloniaviewportcomposition/index.md) | Holds the drawing surface and its in-flight transfer for an Avalonia viewport. |
| [AvaloniaWorkerOutput](avaloniaworkeroutput/index.md) | Adapts one platform worker output to an Avalonia window on its dispatcher. |

