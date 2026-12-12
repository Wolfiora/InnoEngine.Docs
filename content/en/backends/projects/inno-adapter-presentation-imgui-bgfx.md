---
# Identity metadata. Set once; other pages reference uid through contracts.
uid: project.inno-adapter-presentation-imgui-bgfx
kind: project

# Relation metadata. Name actual engine projects and page identities; validation rejects unknown values.
owners: [Inno.Adapter.Presentation.ImGui.Bgfx]

# Authoring metadata. Edit these fields and the text below.
title: Inno.Adapter.Presentation.ImGui.Bgfx
description: "Editor draw-data rendering, correct output color transfer and protected BGFX viewport retirement."
---
# Inno.Adapter.Presentation.ImGui.Bgfx

Editor draw-data rendering, correct output color transfer and protected BGFX viewport retirement.

## Present Editor draw data

[ImGui rendering and viewport lifetime](../imgui-rendering.md) explains linear composition, explicit output encoding, shader product identity and safe retirement. This adapter is outside user Render Pipelines and ordinary game scripts.

The product supplies `BgfxImGuiRenderer.Create` to the shared presentation provider alongside the window integration. BGFX borrows each viewport target while render passes use its surface. A successfully created platform context owns the renderer; an outer presentation wrapper must not dispose it again. Input continues through existing SDL/Core Events services.

## Close without racing submission

`RetireViewportAsync` suppresses later draws and delegates to the device's surface-retirement task. DrainViewportRetirements runs on the owner thread at a closed-frame safe point. Retain GPU and window owners until their actual retirement completes. Embedded shader artifacts are validated build outputs; runtime does not compile or select a different target from host properties.

## Source boundary

[The source project](https://github.com/Wolfiora/InnoEngine/blob/022c4917f784020905c41e09c524420e0c22d3d9/backends/ImGui/runtime/Inno.Adapter.Presentation.ImGui.Bgfx/Inno.Adapter.Presentation.ImGui.Bgfx.csproj) defines the selected host declarations. Script projection and platform execution require their separate evidence.
