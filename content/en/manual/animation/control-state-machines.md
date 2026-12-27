---
# Identity metadata. Set once; other pages reference uid through contracts.
uid: manual.animation.control-state-machines
kind: how-to

# Relation metadata. Name actual engine projects and page identities; validation rejects unknown values.
owners:
  - Inno.Animation
  - Inno.Animation.Runtime
contracts:
  - manual.animation.play-clips

# Authoring metadata. Edit these fields and the text below.
title: Drive an animation state machine
description: Start an Animation asset as one playback, set its parameters from a script and read the current state and transition.
aliases:
  - animation controller
  - animation parameters
  - blend tree
---
# Drive an animation state machine

An Animation asset (`AnimationAsset`, `.ianimation`) holds clips, states, transitions, blend trees and parameters. Starting it creates one playback that moves between states by itself; a script steers it only through parameters. Author the asset in the [Animation panel](../editor/animation.md).

Targets, handles, clocks, layers and weights behave as described in [Play a clip against an explicit target](play-clips.md). This page covers what a state machine adds.

## Start the asset

Call `Animation.Play` with the asset, an `AnimationTarget` and optionally `AnimationPlayOptions`. The playback starts in the default state of the asset with the default value of every parameter.

The definition is captured when playback starts. Later edits to the asset do not change a running playback. `Play` throws `InvalidOperationException` when the definition is missing or invalid, or when no playback slot is free, and `ArgumentException` when the target or options are invalid.

## Set parameters

Parameters are addressed by their `id`, not by name. Read the `parameters` of the asset once and keep the IDs you need.

| Parameter | Write | Read | Used by |
| --- | --- | --- | --- |
| Bool | `Animation.SetBool` | `Animation.TryGetBool` | Transition conditions |
| Float | `Animation.SetFloat` | `Animation.TryGetFloat` | Blend trees |
| Trigger | `Animation.Trigger` | — | Transition conditions |

Each call returns `false` when the handle is stale, the parameter does not exist or it has another kind. `SetFloat` also rejects a value that is not finite. `SetBool` does not accept a trigger.

A trigger stays armed until a transition whose conditions name it is taken. That transition resets it.

## How a transition is chosen

Each update the playback checks the transitions in their authored order and takes the first one that qualifies:

- Its source is the current state, or it starts from Any State.
- Its destination exists and is not the current state.
- If it has an exit time, the current state has played at least that fraction of its motion. A state without a motion never reaches an exit time.
- Every condition holds. A condition compares one Bool or trigger parameter with `true` or `false`.

A transition with a positive duration blends from the source state to the destination over that many seconds. Otherwise the state changes at once.

## How a blend tree is sampled

A blend tree state picks the two motions whose thresholds enclose the current value of its Float parameter and weights them by the position of the value between the two thresholds. The duration of the state is interpolated the same way. Below the lowest threshold or above the highest, the nearest motion plays alone.

## Read the current state

`Animation.TryGetControllerStatus` fills an `AnimationControllerStatus`:

| Member | Meaning |
| --- | --- |
| `state` | ID of the current state |
| `stateSeconds` | Seconds spent in that state |
| `destinationState` | ID of the state being entered, during a transition |
| `transition` | ID of the active transition |
| `transitionProgress` | Progress of the active transition |

It returns `false` for a stale handle and for a playback that was started from a single clip. `Animation.TryGetState` also works for a state machine; its time is that of the dominant motion.

## Troubleshoot

- **A parameter call returns `false`:** check that the ID comes from the asset that started this playback and that the kind matches the call.
- **A transition never fires:** check its exit time, the order of transitions that leave the same state and each condition value.
- **A blend tree state shows nothing:** give the tree a Float parameter and at least one motion with a finite threshold.
