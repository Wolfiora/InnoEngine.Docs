---
# Identity metadata. Set once; other pages reference uid through contracts.
uid: project.inno-adapter-presentation-imgui-sdl3
kind: project

# Relation metadata. Name actual engine projects and page identities; validation rejects unknown values.
owners: [Inno.Adapter.Presentation.ImGui.Sdl3]

# Authoring metadata. Edit these fields and the text below.
title: Inno.Adapter.Presentation.ImGui.Sdl3
description: "SDL3 application and window integration, frame driving, input and detached viewport lifetime."
---
# Inno.Adapter.Presentation.ImGui.Sdl3

SDL3 application and window integration, frame driving, input and detached viewport lifetime.

## Compose and retire a context

[Own an ImGui context](../imgui-context.md) explains explicit application/window/interaction inputs, successful renderer transfer, frame borrowing, callback quiescence and retryable retirement. The adapter does not infer platform policy or duplicate window/event ownership.

## Prepare before the first frame

Custom font styles require an explicit deployed file with the required glyphs and license. Register on the owner thread before the first RenderFrame; the native atlas owns loaded data. The engine's English default styles merge licensed icons but do not scan installed fonts or supply an automatic localization fallback. Game shaping belongs to Text.

Render preparation runs after context/metric selection but before NewFrame. Reentry/Dispose is rejected during the operation. Failed drawing closes only the owned frame and never publishes partial data; callers balance their own scopes. Draw pointers expire on the next frame/retirement.

The shared ImGui assembly owns the font registry, icon catalog and bundled files. SDL3 initializes the atlas for each new context and releases its registration when that context retires. Other live contexts keep their font handles.

## Source boundary

[The source project](https://github.com/Wolfiora/InnoEngine/blob/022c4917f784020905c41e09c524420e0c22d3d9/backends/ImGui/runtime/Inno.Adapter.Presentation.ImGui.Sdl3/Inno.Adapter.Presentation.ImGui.Sdl3.csproj) defines the selected host declarations. Script projection and platform execution require their separate evidence.
