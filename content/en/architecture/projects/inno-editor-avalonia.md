---
# Generated metadata. Maintained by project synchronization tooling.
uid: project.inno-editor-avalonia
symbol: project:Inno.Editor.Avalonia
title: Inno.Editor.Avalonia
kind: project
owners:
- Inno.Editor.Avalonia
sourceFingerprint: 8d034b0bb68aab846e93077b4348a912121219bf19c7244f5190749e625a522c
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

# Inno.Editor.Avalonia

## Source contracts

### Inno.Editor.Avalonia.AvaloniaEditorDesktop (engine)

Hosts the Editor on the desktop application's main thread.

### Inno.Editor.Avalonia.AvaloniaEditorPanel (engine)

Hosts one Avalonia view per visible interval of an interactive Editor panel.

### Inno.Editor.Avalonia.AvaloniaEditorRuntime (engine)

Presents an active interaction runtime in an Avalonia workbench.

### Inno.Editor.Avalonia.AvaloniaExecutionSurface (engine)

Provides the worker's primary surface to the platform renderer without creating an input endpoint.

### Inno.Editor.Avalonia.AvaloniaInspectorControls (engine)

Creates shared presentation controls for Inspector and Settings content.

### Inno.Editor.Avalonia.AvaloniaPlatformProvider (engine)

Connects the Editor's platform session to the Avalonia desktop dispatcher.

### Inno.Editor.Avalonia.AvaloniaPresentationProvider (engine)

Binds the Editor presentation to the platform window supplied by the Avalonia dispatcher.

### Inno.Editor.Avalonia.AvaloniaPreviewControl (engine)

Displays a borrowed preview handle while mounted and visible in an Editor window.

### Inno.Editor.Avalonia.AvaloniaPreviewControls (engine)

Creates preview controls for the active Avalonia Editor session. Request this service in an Editor extension constructor and mount its controls in the extension's view.

### Inno.Editor.Avalonia.AvaloniaScriptPresentationCompiler (engine)

Adapts the Avalonia SDK's resource and XAML compilation tasks to Editor script emission.

### Inno.Editor.Avalonia.AvaloniaSharedImage (engine)

Owns one renderer texture whose contents can be transferred to the Avalonia compositor.

### Inno.Editor.Avalonia.AvaloniaStateGraph (engine)

Displays a state machine in the shared node editor. Callbacks describe edits; the caller owns its document and history.

### Inno.Editor.Avalonia.AvaloniaStateGraphEdge (engine)

Describes a directed transition between two states.

### Inno.Editor.Avalonia.AvaloniaStateGraphNode (engine)

Describes a state to present on the shared graph canvas.

### Inno.Editor.Avalonia.AvaloniaTimeline (engine)

Displays a frame ruler, playhead and one lane of keys for an editor document. The caller owns playback, document edits and history.

### Inno.Editor.Avalonia.AvaloniaViewPanel`1 (engine)

Creates an Avalonia control when an Editor panel opens.

### Inno.Editor.Avalonia.AvaloniaViewportComposition (engine)

Holds the drawing surface and its in-flight transfer for an Avalonia viewport.

### Inno.Editor.Avalonia.AvaloniaWorkerOutput (engine)

Adapts one platform worker output to an Avalonia window on its dispatcher.

