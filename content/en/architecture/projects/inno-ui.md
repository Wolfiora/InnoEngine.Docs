---
# Generated metadata. Maintained by project synchronization tooling.
uid: project.inno-ui
symbol: project:Inno.UI
title: Inno.UI
kind: project
owners:
- Inno.UI
sourceFingerprint: 730efecf943ea938d3b3979698215a155e388fd70b0800c686a413e72f35d030
contracts: []
outdatedFor: d1e1a5a2bcb140dc6eec185c4b872e3a728801cf3a2b398d352370ac0bdf78d0

# Authoring metadata. Edit these fields and the explanation below.
source: FLwolfy
description:
- Backend-neutral retained documents, execution scopes, input, events and immutable rendering deltas.
outdated: false
---
# Inno.UI

This project defines the retained UI contract without selecting a native layout library, GPU renderer or scene implementation. Start with [displaying a UI document](../../manual/ui/use-documents.md). Backend authors also use the explicit provider and frame-building interfaces.

## Document and frame contract

Create a context with positive physical pixel dimensions and a finite positive density. Documents belong to that context. Hide preserves document state; close releases it; context destruction ends all of its documents. Handles are assigned only by an owner and must not be serialized as persistent identities or reused after retirement.

Document sources and fragments carry an explicit language identity. Imported documents additionally identify their required implementation. `SetText` accepts plain Unicode; `SetContent` accepts intentional language-specific markup. Mutation booleans report an existing target and applied operation, not an old/new value comparison.

`Update` advances interaction/layout. `DrainEvents` transfers the backend's queued event snapshot. `Render` returns immutable resource deltas and ordered commands; it does not submit GPU work. Consumers preserve retained resources between frames, apply premultiplied RGBA8 texture updates, and retire GPU allocations under their own in-flight protection.

## Host and script surfaces

Host infrastructure uses `IUIService` explicitly. Runtime scripts use the projected `InnoEngine.UI` namespace and a host-bound `UI` facade. The current export manifest includes `UIInputSnapshot`, document/font asset data, handles, events and render-frame data. Backend capabilities, `IUIBackend`, font registration and `UIRenderFrameBuilder` remain host/backend contracts.

Execution scopes bind an owner and must be released in strict last-in-first-out order. They do not make native operations concurrent or move them to an owner thread. No active scope is an explicit failure.

## Ownership and validation

`UITextureData` copies its input pixels. Backend frame builders take exclusive ownership of supplied update arrays; callers must never mutate them after transfer. Retirement frames copy their supplied handle arrays. Immutable managed data does not extend a native handle's valid lifetime.

Capability selection is explicit. Unsupported languages or face selection must remain visible failures; a backend must not silently choose another implementation. Default/unassigned handle structs are not valid resources.

Read [UI lifetimes](../ui-lifetime.md) and [render-frame consumption](../../extending/ui-render-frames.md) before implementing a consumer.

## Reference

[Browse types and exact member contracts](../../api/engine/ui/index.md).

A `UIInputSnapshot` retains the ordered input snapshot. Use `MapPointer` for an embedded surface so individual pointer transitions and the final mouse position use the same coordinate transform.

## Logical script references

The compiler-selected script declarations are separate from this project's host CLR surface. Read the script calling guide and the associated module contracts before using a projected member.

- [Runtime script API](../../api/scripting/index.md)
