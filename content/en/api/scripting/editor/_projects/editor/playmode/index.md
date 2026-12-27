---
uid: api.directory.scripting.editor._projects.editor.playmode
title: "PlayMode"
kind: landing
owners: []
---

# PlayMode

Find types in this project category. Each type links to its exact declarations and member contracts.

## Types

| Type | Purpose |
| --- | --- |
| [EditorFrameStep](../../../editorframestep/index.md) | Selects how many fixed-delta frames a paused preview or Play session simulates. |
| [EditorInputActionReading](../../../editorinputactionreading/index.md) | Reports scalar components and activation flags for an action observed in Play. |
| [EditorInputDeviceReading](../../../editorinputdevicereading/index.md) | Reports one device from the same Play frame as the evaluated actions. |
| [EditorInputMonitor](../../../editorinputmonitor/index.md) | Reports device and action readings from the most recent Play input frame. |
| [EditorPlayModeEnter](../../../editorplaymodeenter/index.md) | Configures one Play Mode entry requested by an action client. |
| [EditorPlayModeSnapshot](../../../editorplaymodesnapshot/index.md) | Describes the Play Mode state observed by automation clients. |
| [EditorPlayModeState](../../../editorplaymodestate/index.md) | Identifies the current relationship between editor documents and game simulation. |
| [EditorPreviewActionIDs](../../../editorpreviewactionids/index.md) | Identifies preview operations shared by presentation and automation clients. |
| [EditorPreviewCapture](../../../editorpreviewcapture/index.md) | Requests a PNG copy of an owned preview&#39;s rendered output. |
| [EditorPreviewCaptureState](../../../editorpreviewcapturestate/index.md) | Describes the latest PNG capture requested for one preview. |
| [EditorPreviewInitializer](../../../editorpreviewinitializer/index.md) | Initializes an isolated scene copy using a plugin-defined neutral state payload. |
| [EditorPreviewRender](../../../editorpreviewrender/index.md) | Requests an owned preview output through the host&#39;s existing viewport contributors. |
| [EditorPreviewSnapshot](../../../editorpreviewsnapshot/index.md) | Describes one currently owned preview without retaining runtime or plugin instances. |
| [EditorPreviewStart](../../../editorpreviewstart/index.md) | Supplies explicit initial state for a preview/start action targeting an open editing scene. |
| [EditorRuntimeInput](../../../editorruntimeinput/index.md) | Describes one virtual device event or focus operation for runtime/input; only the members used by P:InnoEditor.PlayMode.EditorRuntimeInput.kind are read. |
| [EditorRuntimeInputKind](../../../editorruntimeinputkind/index.md) | Selects the virtual device event injected into a runtime world. |
| [EditorRunUntil](../../../editorrununtil/index.md) | Describes a bounded runtime/run-until request that steps the target&#39;s world until one of its properties satisfies a comparison. |
| [EditorRunUntilComparison](../../../editorrununtilcomparison/index.md) | Compares a runtime property value with the expected value of a runtime/run-until condition. |
| [IEditorPlayMode](../../../ieditorplaymode/index.md) | Controls the editor&#39;s isolated game-simulation session. |
| [IEditorPreviewSessions](../../../ieditorpreviewsessions/index.md) | Reads independent scene previews owned by the current Editor workspace. |

