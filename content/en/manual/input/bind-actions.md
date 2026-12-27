---
# Identity metadata. Set once; other pages reference uid through contracts.
uid: manual.input.bind-actions
kind: how-to

# Relation metadata. Name actual engine projects and page identities; validation rejects unknown values.
owners:
  - Inno.Input
  - Inno.Input.Runtime
  - Inno.Editor.Assets
contracts:
  - manual.input.read-input

# Authoring metadata. Edit these fields and the text below.
title: Bind actions to keys, buttons and gamepads
description: Author an Input Action Profile, select it for the project and read named actions from a script.
aliases:
  - input actions
  - action map
  - gamepad
  - key bindings
---
# Bind actions to keys, buttons and gamepads

An action gives gameplay a name such as `jump` or `move` instead of a physical key. An Input Action Profile declares the actions and the controls bound to each, so the same script works with the keyboard, the mouse and a gamepad. Raw device state stays available through [Read keyboard, pointer and text input](read-input.md).

## Create a profile

In the [File panel](../editor/files.md), use the asset creation menu and select **Input > Action Profile**. The new asset, `Input Actions.iasset`, contains one map `gameplay` with one Button action `confirm`, bound to Enter and to the South button of a gamepad.

Select the asset and edit it in the [Inspector](../editor/inspector.md). A profile has three levels:

| Level | Fields | Notes |
| --- | --- | --- |
| Map | `id`, `priority`, `enabledByDefault`, `actions` | Actions that are enabled together |
| Action | `id`, `kind`, `bindings` | The ID is unique across the whole profile |
| Binding | `id`, `deviceID`, `controlID`, `modifiers`, `deadZone`, `direction`, `processorID`, `processorConfig` | One slot that contributes to the action |

IDs are case-sensitive. Scripts and saved player bindings refer to them, so keep them stable once they are in use.

### Choose the action kind

| Kind | Value |
| --- | --- |
| `Button` | 0 or 1 on X |
| `Axis` | X from -1 to 1 |
| `Vector2` | X and Y, clamped to the unit circle |

Each active binding adds its `direction` multiplied by the control value. For a `Button`, a binding counts once its contribution reaches 0.5. For a keyboard `move` action of kind `Vector2`, use four bindings with the directions (0, 1), (0, -1), (-1, 0) and (1, 0).

### Assign controls

The **Bindings** section lists every slot as `map/action/binding` with a **Capture** button. Select it and press a key, a mouse button or a gamepad control; the slot stores that control and the modifier keys held with it. Capture ends when the button loses focus.

| Device | `deviceID` | `controlID` |
| --- | --- | --- |
| Keyboard | `inno.input.keyboard` | `KeyCode` name, such as `Space` |
| Mouse buttons | `inno.input.pointer` | `MouseButton` name |
| Gamepad | `inno.input.gamepad` | `GamepadControl` name, such as `South` or `LeftX` |

`deadZone` is from 0 up to, but not including, 1. Values above it are rescaled to the full range. `modifiers` accepts Alt, Control, Shift and Super; all listed modifiers must be held. The section also lists bindings that conflict with each other.

During Play Mode the section shows the keys, pointer and connected devices of the current input frame.

## Select the profile for the project

Open the project settings and choose the profile in the input actions setting; see [Change Editor and project settings](../editor/settings.md). New Play, Preview and Player sessions install that profile. Without a profile, sessions provide raw input only.

A session copies the profile when it starts. Edits to the asset apply to the next session.

## Read actions from a script

`Input.actions` returns the `InputActionFrame` evaluated for the current runtime frame.

| Member | Use |
| --- | --- |
| `TryGetAction(id, out state)` | Read one action. Returns `false` when the profile does not declare the ID. An action in a disabled map is declared and reads as zero. |
| `state.value` | Current value, in the shape of the action kind |
| `state.active` | The value is not zero |
| `state.pressed`, `state.released` | The action became active or inactive at least once during this frame |
| `edges` | Every activation and deactivation in order, when one frame holds several |
| `diagnostics` | Bindings whose control, device or processor could not be resolved |

Use `pressed` for an action that should happen once, and `value` or `active` for continuous behavior.

## Switch maps

`Input.SetActionMapEnabled(mapID, enabled)` enables or disables a map from the next runtime frame. It returns `false` when the profile has no such map or the host supplies no action service.

Maps are evaluated from the highest `priority` down; equal priorities use the order of their IDs. When a binding in a higher map is active, the same control is ignored in lower maps for that frame. Use this for a menu map that takes the confirm key away from gameplay while it is enabled.

## Troubleshoot

- **`TryGetAction` returns `false`:** the ID does not match, or the project has no profile selected.
- **An action stays at zero:** check that its map is enabled, that no higher map uses the same control, and read `Input.actions.diagnostics`.
- **A gamepad binding reports no connected device:** no device of type `inno.input.gamepad` is connected in this session.
- **A binding with a processor is inactive:** the session has not registered that `processorID`. A missing or failing processor leaves the slot at zero.
