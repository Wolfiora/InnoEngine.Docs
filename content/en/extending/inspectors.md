---
# Identity metadata. Set once; other pages reference uid through contracts.
uid: extending.inspectors
kind: how-to

# Relation metadata. Name actual engine projects and page identities; validation rejects unknown values.
owners:
  - Inno.Editor.Interactions
  - Inno.Editor.Inspection
exampleMode: host
exampleProjects:
  - Inno.Editor.Interactions
contracts:
  - project.inno-editor-inspection

# Authoring metadata. Edit these fields and the text below.
title: Add an Inspector drawer
description: Replace an Inspector body or one property field while the host
  keeps headers, validation and History.
---
# Add an Inspector drawer

The Inspector presents standard fields for every visible property. An extension can replace the body shown for one type with `EditorInspector`, or replace one property's field with `EditorPropertyDrawer`. Both describe their content with the shared builder, so they need no UI framework reference. Both live in `Inno.Editor.Interactions`.

## Choose a target drawer

| Extension | Registered by | Replaces |
| --- | --- | --- |
| `EditorInspector` | `[EditorInspector(typeof(T), includeDerived)]` | The body below the host's header for an object, component or asset of type `T`. |
| `EditorPropertyDrawer` | `[EditorPropertyDrawer(typeof(T), "property")]` | The field of one serialized property on the exact type `T`. |

An Inspector target must be a closed class type. The exact type takes precedence over an inheritable base declaration, and each type permits one registration. `includeDerived` matches derived classes only when there is no closer registration.

A property drawer is built for a visible, editable property on a single selection. A read-only or mixed selection uses the standard field. The presentation also uses default layouts for multiple or missing targets.

## Read the target

`EditorInspectorTarget` identifies the single selection being inspected. It does not hold a live object or draft.

| Value | Set when inspecting |
| --- | --- |
| `reference` | A scene, object, component or system. |
| `moduleID` | The configuration of an active module. |
| `assetPath`, `assetID` | An asset. |
| `documentID`, `revision` | An editable asset draft. `documentID` is empty when no draft is open. |

`isReadOnly` is `true` for an asset from a read-only installed source. A view can still offer navigation and previews, but must not submit asset edits.

## Route changes through the feature

The host renders the selection and component headers and owns document Apply and Revert. A custom Inspector submits edits through shared Editor actions from `context.actions`. To keep a standard field inside a custom scene Inspector layout, call `content.AddPropertyRow` with the property name; the host keeps that field's drawer, validation and History.

A property drawer never modifies the target. It receives the current serialized value as `valueJson` and a `setValue` callback. Call `setValue` with replacement JSON from a control callback while the content is active. The owner of the property validates the value and records History.

Return `false` from the drawer's `BuildContent` to fall back to the standard field. Call `content.UsePropertySection()` to present the drawer as a full-width section titled by the host instead of an inline row.

## Host drawer examples

A custom Inspector body that keeps one host row and adds a label:

```csharp
using Inno.Editor.Interactions;

public sealed class Spawner
{
    public int count { get; set; }
}

[EditorInspector(typeof(Spawner))]
public sealed class SpawnerInspector : EditorInspector
{
    protected override void BuildContent(
        EditorPanelContent content,
        EditorInspectorTarget target,
        EditorContext context
    ) {
        content.AddPropertyRow(nameof(Spawner.count));
        content.AddLabel("Spawns happen at the start of each wave.");
    }
}
```

A property drawer that offers a reset button and otherwise keeps the standard field:

```csharp
using System;
using Inno.Editor.Interactions;

[EditorPropertyDrawer(typeof(Spawner), nameof(Spawner.count))]
public sealed class SpawnerCountDrawer : EditorPropertyDrawer
{
    protected override bool BuildContent(
        EditorPanelContent content,
        EditorInspectorTarget target,
        string valueJson,
        Action<string> setValue
    ) {
        if (target.isReadOnly)
        {
            return false;
        }
        content.AddLabel("Count: " + valueJson);
        content.AddButton("Reset", () => setValue("0"));
        return true;
    }
}
```

## Related guidance

- [Build consistent Editor controls](editor-widgets.md) lists the builder members.
- [Register an action and menu](editor-actions.md) covers the actions an Inspector submits.
- [Inno.Editor.Annotations](../architecture/projects/inno-editor-annotations.md) describes the attributes that shape standard fields.
- [Inspect and edit properties](../manual/editor/inspector.md) describes the Inspector from the user's side.
