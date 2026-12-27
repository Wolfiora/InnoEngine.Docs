---
# Generated metadata. Maintained by project synchronization tooling.
uid: project.inno-input-runtime
symbol: project:Inno.Input.Runtime
title: Inno.Input.Runtime
kind: project
owners:
- Inno.Input.Runtime
sourceFingerprint: 9a3f6cca267cee83bb32af3e91726c22f7b65478b9b5cdf17eb074a80af8b315
contracts: []
outdatedFor: 53078dee219ed8bcef83abb34447d6a0f5d6d038497db708d378e6796224c599

# Authoring metadata. Edit these fields and the explanation below.
source: FLwolfy
description:
- Session ownership and frame-scoped access for a selected input backend.
outdated: false
---
# Inno.Input.Runtime

This project integrates physical input with the runtime subsystem lifecycle. Each session gets its own `IInputBackend`, immutable current snapshot and frame scope. The implementation does not depend on SDL or a real input device.

## Compose a session

`RuntimeSessionOptions.createSubsystems` supplies the session's subsystem bindings. The standard input binding creates a backend from the selected input source and passes the owning session's identity allocator and event dispatcher to `InputRuntime`. Each session owns its backend and device connections.

The factory's stable subsystem identity is `inno.runtime.input`, with order `-1000`. A null callback is rejected; a callback returning null fails session creation. Construction failure follows the runtime's compensation protocol for already-created subsystems.

## Frame and lifetime contract

`InputRuntime` takes ownership of the backend. At `OnBeginFrame`, it captures the frame-indexed snapshot once and registers an `InputExecutionContext` scope through `OwnFrameScope`. Runtime frame teardown closes scopes in reverse order, including incomplete-frame compensation.

The subsystem releases its backend in `OnStop` after its frame scope and owned work have quiesced. The host drives this lifecycle. Do not dispose the transferred backend independently or share one backend instance across sessions.

The current snapshot is initially empty. Capturing a new frame replaces the service's snapshot; previously returned immutable snapshots retain their old values. Callers must use the session's current frame rather than interpreting an old retained snapshot as fresh input.

## Boundary and validation

The domain can be tested with synthetic backends without Native preparation. Real platform event translation, window focus and Editor GameView filtering have separate integration requirements. Passing the domain suite does not validate a physical device or a native window.

Read [the input task](../../manual/input/read-input.md) for consumption and [event backend composition](inno-adapter-input.md) for the shared platform-event path.

## API reference

Exact constructor, factory and protected lifecycle declarations are captured from the selected engine source.

[Browse input runtime types](../../api/engine/input/runtime/index.md).
