---
uid: api.directory.engine.input
title: "Input"
kind: landing
owners: []
---

# Input

Find types in this project category. Each type links to its exact declarations and member contracts.

## Categories

| Category | Purpose |
| --- | --- |
| [Runtime](runtime/index.md) | Session ownership and frame-scoped access for a selected input backend. |

## Types

| Type | Purpose |
| --- | --- |
| [Gamepad](gamepad/index.md) | Queries standard gamepads through the same session-owned device protocol as plugin devices. |
| [IInputActionService](iinputactionservice/index.md) | Exposes the optional per-session action mapping service alongside raw input. |
| [IInputBackend](iinputbackend/index.md) | Captures complete input state from one platform backend at frame boundaries. |
| [IInputDeviceSource](iinputdevicesource/index.md) | Admits device instances into one session&#39;s ordered input stream. |
| [IInputService](iinputservice/index.md) | Exposes the current immutable input snapshot to runtime systems and scripts. |
| [Input](input/index.md) | Provides script-friendly access to the current frame&#39;s input snapshot. |
| [InputActionBinding](inputactionbinding/index.md) | Describes a stable binding slot and its contribution to an action. |
| [InputActionDefinition](inputactiondefinition/index.md) | Describes a named action and its authored binding slots. |
| [InputActionEdge](inputactionedge/index.md) | Records one ordered activation or deactivation of an action in the captured frame. |
| [InputActionFrame](inputactionframe/index.md) | Freezes the evaluated action values and ordered activation edges for one runtime frame. |
| [InputActionKind](inputactionkind/index.md) | Determines the dimensions and normalization of an action. |
| [InputActionMap](inputactionmap/index.md) | Groups actions that activate together and share an input priority. |
| [InputActionProfile](inputactionprofile/index.md) | Stores authored action maps independently of the current session and player overrides. |
| [InputActionState](inputactionstate/index.md) | Contains an action&#39;s final value and aggregate edges from one evaluation frame. |
| [InputChange](inputchange/index.md) | One neutral transition in delivery order. Retained values do not hold event handlers or platform buffers. Key and button fields apply to their respective kinds; position holds movement or wheel values. Composition values apply to compositio… |
| [InputChangeKind](inputchangekind/index.md) | Identifies ordered keyboard, pointer and text transitions. |
| [InputDeviceChange](inputdevicechange/index.md) | Describes one ordered transition retained independently of the plugin that produced it. |
| [InputDeviceChangeKind](inputdevicechangekind/index.md) | Identifies a connection lifetime or control transition. |
| [InputDeviceConnection](inputdeviceconnection/index.md) | Owns one device connection. Its identity distinguishes simultaneous devices and changes on reconnect. |
| [InputDeviceEvent](inputdeviceevent/index.md) | Announces a committed device transition through the owning session&#39;s event dispatcher. Platform changes collected during capture are queued for the session&#39;s post-capture event flush. Provider changes outside capture dispatch synchronously… |
| [InputDeviceState](inputdevicestate/index.md) | Freezes the current control values for one connected instance at a frame boundary. |
| [InputExecutionContext](inputexecutioncontext/index.md) | Binds one input service to the current asynchronous execution context. |
| [InputProjectSettings](inputprojectsettings/index.md) | Selects the default action profile for new Editor Play, Preview and Player sessions. |
| [InputSnapshot](inputsnapshot/index.md) | Captures immutable keyboard and pointer state at one runtime frame boundary. |
| [ITextInputService](itextinputservice/index.md) | Admits caller-owned text-entry requests into the current input session. |
| [TextInputSession](textinputsession/index.md) | Owns one text-entry request in an input session. The host admits it only while its surface owns focus. Dispose when the text control closes or its owning system/plugin retires. All calls belong to the owning runtime execution thread; no nat… |

