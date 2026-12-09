---
# Generated metadata. Maintained by project synchronization tooling.
uid: project.inno-editor-assets-imgui
symbol: project:Inno.Editor.Assets.ImGui
title: Inno.Editor.Assets.ImGui
kind: project
owners:
- Inno.Editor.Assets.ImGui
sourceFingerprint: 39bdb6eac225071358db3b316265709b9a83293f49880e6481158c309c91f1ea
contracts: []
outdatedFor: ed8606ee9e82c3cb444ed67646ffa228754558625df89234dec3d5045be6049b

# Authoring metadata. Edit these fields and the explanation below.
source: FLwolfy
description:
- Reusable asset browsing state, icon discovery, styles and inspection presentation.
outdated: false
---
# Inno.Editor.Assets.ImGui

Reusable asset browsing state, icon discovery, styles and inspection presentation.

## Present asset-owned behavior

[Extend browsing](../../extending/asset-browser.md) explains type/extension icon resolution, Settings-backed glyphs, declared asset behavior and neutral presentation state. File Browser consumes this module; source editing, archiving and History remain in Assets. No Inspector-panel dependency is needed.

Product composition explicitly deploys the assembly. Current TypeRegistry/Editor Registry generations discover declarations and publish complete candidates; no directory scan or global parallel registry is used. Embedded hosts must contribute required appearance settings instead of borrowing another owner's defaults.

AssetBrowserStyle captures current Zoom once without retaining a session or applying DPI twice. Draw controls only in the current owner-thread UI scope. Across frames retain stable IDs/neutral values, not plugin instances, types or delegates. Missing, read-only and unassigned states retain different meaning.

## Source boundary

[Source project](https://github.com/Wolfiora/InnoEngine/blob/a3cd152241ca0cd16293cfac5151378169d697cf/src/editor/presentation/Inno.Editor.Assets.ImGui/Inno.Editor.Assets.ImGui.csproj). Declarations, script selection and runtime behavior require separate matching evidence.

## API reference

[Types and exact member contracts](../../api/engine/editor/assets/imgui/index.md) retain the engine-owned declarations and captured XML.

## Logical script references

The compiler-selected script declarations are separate from this project's host CLR surface. Read the script calling guide and the associated module contracts before using a projected member.

- [Editor script API](../../api/scripting/index.md)
