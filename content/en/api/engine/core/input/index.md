---
uid: api.directory.engine.core.input
title: "Input"
kind: landing
owners: []
---

# Input

Find types in this project category. Each type links to its exact declarations and member contracts.

## Types

| Type | Purpose |
| --- | --- |
| [GamepadControl](gamepadcontrol/index.md) | Physical positions in the standard gamepad protocol, independent of vendor button labels. Stick axes range from -1 to 1; triggers range from 0 to 1; buttons are 0 or 1. Positive X points right and positive Y points down. |
| [KeyCode](keycode/index.md) | Represents a backend-neutral physical key used by runtime input and editor shortcut contracts. |
| [KeyModifier](keymodifier/index.md) | Identifies the supported key modifier values for this contract. |
| [MouseButton](mousebutton/index.md) | Identifies the supported mouse button values for this contract. |
| [MouseCursor](mousecursor/index.md) | Identifies the supported mouse cursor values for this contract. |
| [TextComposition](textcomposition/index.md) | Immutable, uncommitted input-method text. Selection offsets count UTF-16 code units. A null composition in an input snapshot means that no composition is active. |
| [TextInputArea](textinputarea/index.md) | Describes the caret rectangle for platform text entry in the input surface&#39;s logical coordinates. Values are copied across host boundaries; they contain no window or platform ownership. |
| [TextInputRequest](textinputrequest/index.md) | Copies one live text-control identity and its caret across input and platform ownership boundaries. Replacing the owner cancels composition even when the destination window is unchanged. |

