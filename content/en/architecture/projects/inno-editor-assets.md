---
# Generated metadata. Maintained by project synchronization tooling.
uid: project.inno-editor-assets
symbol: project:Inno.Editor.Assets
title: Inno.Editor.Assets
kind: project
owners:
- Inno.Editor.Assets
sourceFingerprint: 7d2b82d67d27dcc486374de1ea8f03361671e03b95b4e26e8d90d2bd96e1b7be
contracts: []
outdatedFor: 1e5b7e56f3bf0ab3ddc34c33244a4e90e80b39d5f039631397742faa246b7283

# Authoring metadata. Edit these fields and the explanation below.
source: FLwolfy
description:
- Reusable source asset drafts, creation templates, file edits and operation-scoped sample progress.
outdated: false
exampleMode: host
exampleProjects:
- Inno.Editor.Assets
---
# Inno.Editor.Assets

Reusable source asset drafts, creation templates, file edits and operation-scoped sample progress.

## Extend the shared asset workflow

[Asset creation and draft editing](../../extending/asset-drafts.md) explains template discovery, importer/processor identity, source ownership and immediate neutral History. The feature does not introduce another asset database, document service or undo stack. Material and Pipeline reuse AssetDraftDocuments rather than encoding their own source/recovery protocol.

## Keep editing and saving distinct

The owning feature dispatches a batch of versioned assignments through its edit action. Continuous gestures share a transaction/merge key; Commit ends a gesture without saving, and Cancel uses the same History rollback. Multi-document History is not cross-file crash-atomic saving. Canonical reference assets remain read-only, and detached values are callback-scoped.

Save/Revert/dirty close belong to the shared document service. Save publishes source atomically and later import may still fail visibly. Recovery preserves source identity, baseline and draft; conflicting external edits refuse overwrite. Installed assets remain read-only. Batch file edits prevalidate the normalized selection and compensate failures. Sample progress and cancellation identify one live operation.

## Host examples

These use the actual host contracts and borrowed live dependencies. They do not initialize a product or establish lifecycle/device acceptance.

```csharp
using System;
using Inno.Assets;
using Inno.Editor.Assets;

public static class Example0
{
    static AssetDraftAssignment PrepareEdit<T>(
        AssetDraftDocuments<T> documents,
        AssetPath path,
        Action<T> editDetachedDraft
    ) where T : AssetObject
    {
        var id = documents.Open(path);
        Guid revision = documents.GetDraft(id).revision;
        T draft = documents.Read(id);
        editDetachedDraft(draft);
        return documents.CaptureAssignment(id, draft, revision);
    }
}
```

## Script examples

- [Explicit editor-script surface](../../extending/examples/inno-editor-assets-editor-script.md)

## Source boundary

[Source project](https://github.com/Wolfiora/InnoEngine/blob/a3cd152241ca0cd16293cfac5151378169d697cf/src/editor/features/Inno.Editor.Assets/Inno.Editor.Assets.csproj). Declarations, script selection and runtime behavior require separate matching evidence.

## API reference

[Types and exact member contracts](../../api/engine/editor/assets/index.md) preserve captured declarations and source XML.

## Logical script references

The compiler-selected script declarations are separate from this project's host CLR surface. Read the script calling guide and the associated module contracts before using a projected member.

- [Editor script API](../../api/scripting/index.md)
