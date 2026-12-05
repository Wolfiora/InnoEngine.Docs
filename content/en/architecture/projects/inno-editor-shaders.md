---
# Generated metadata. Maintained by project synchronization tooling.
uid: project.inno-editor-shaders
symbol: project:Inno.Editor.Shaders
title: Inno.Editor.Shaders
kind: project
owners:
- Inno.Editor.Shaders
sourceFingerprint: 0e8f11548b8cea94d84f7c10bbcb31471d51ff3d27f7961e12d209c1e9d9b824
contracts: []
outdatedFor: d95dbd2d3803c6c1eb1871168389d9948c48aa42a8d08d99549457dfc9531580

# Authoring metadata. Edit these fields and the explanation below.
source: FLwolfy
description:
- UI-free material source drafts, neutral History and Editor-only shader parameter presentation.
outdated: false
exampleMode: editor-script
exampleProjects:
- Inno.Editor.Shaders
---
# Inno.Editor.Shaders

UI-free material source drafts, neutral History and Editor-only shader parameter presentation.

Read the linked task or ownership explanation before using the exact API below.

## Edit without publishing prematurely

[Material draft editing](../../manual/editor/material-drafts.md) explains detached reads, immediate History samples, atomic batches of versioned assignments, gesture identity and explicit Save/Revert/Close. AssetDraftDocuments supplies codecs, dirty/recovery state and neutral History. The module registry supplies dependencies; the service does not draw ImGui or own a panel.

ShaderParameterPresentation records grouping, descriptions, visibility and finite ranges with native Serialization, stable binding IDs and the owner reference context. It does not mutate runtime shader interfaces or existing parameter values.

## Keep live objects with their owner

Canonical material, referenced assets and published runtime values stay with Assets. Source conflicts preserve drafts and diagnostics; missing sources/types form recovery barriers. Persistent IDs reconnect History after reopening. Shutdown clears generation caches but preserves unsaved recovery. Do not retain detached assets, types, previews or registries across callbacks.

The example below uses the projected Editor-script namespace. The exact reference section separately describes captured host declarations; script availability is not inferred from host presence.

## Executable usage

Supply existing live dependencies on the declared API surface. Compiling the example does not initialize a product or certify a physical device.

```csharp
using System;
using InnoEditor.Shaders;

static void ReadCurrentDraft(
    MaterialDocuments documents,
    Guid assetID
) {
    _ = documents.Read(assetID);
}
```

## Source boundary

[The source project](https://github.com/Wolfiora/InnoEngine/blob/a3cd152241ca0cd16293cfac5151378169d697cf/src/editor/features/Inno.Editor.Shaders/Inno.Editor.Shaders.csproj) defines the selected host declarations. Script projection and platform execution require their separate evidence.

## API reference

[Types and exact member contracts](../../api/engine/editor/shaders/index.md) preserve captured declarations and source XML.

## Logical script references

The compiler-selected script declarations are separate from this project's host CLR surface. Read the script calling guide and the associated module contracts before using a projected member.

- [Editor script API](../../api/scripting/index.md)
