---
# Identity metadata. Set once; other pages reference uid through contracts.
uid: extending.editor-actions
kind: how-to

# Relation metadata. Name actual engine projects and page identities; validation rejects unknown values.
owners:
  - Inno.Editor.Interactions
contracts:
  - api.projects.inno-editor-interactions#generation-and-lifetime-contracts
exampleMode: host
exampleProjects:
  - Inno.Editor.Interactions

# Authoring metadata. Edit these fields and the text below.
title: Register an action and menu
description: Contribute a typed Editor operation through the shared menu,
  shortcut and toolbar resolver.
---
# Register an action and menu

An action owns an operation; a menu or shortcut presents it. Use the same registration for context menus, ordinary menus and supported toolbar placements so availability, target selection and execution cannot drift apart.

## Prerequisites

Your extension must participate in the Editor's discovered generation. This host example references Core Identity and Editor Interactions. It returns the target identity to the caller. Project-content mutations should use their domain facade and [record History](editor-history.md).

## Define a typed operation

```csharp
using Inno.Core.Identity;
using Inno.Editor.Interactions;

[EditorAction("sample/items/identify", "sample/items")]
[EditorMenu("sample/items/identify", "sample/items", "Item/Identify", order: 200)]
public sealed class IdentifyItemAction : EditorAction<IdentityObject>
{
    protected override EditorActionResult Execute(EditorActionContext<IdentityObject> context)
        => EditorActionResult.Success(EditorObjectReference.Capture(context.target));
}
```

Keep stable IDs with the owning feature. Area and action ID are independent; the target's actual type participates in dispatch. Resolution prefers the exact area, then target specificity and priority. A missing or unavailable action returns an unsuccessful result with its status and message. Argument actions validate the actual argument type before dispatch and expose a typed context rather than a raw argument bag.

## Build the menu at the interaction target

```csharp
using Inno.Core.Identity;
using Inno.Editor.Interactions;

internal static class ItemMenu
{
    public static EditorMenuModel Read(
        EditorInteractions interactions,
        IdentityObject target
    ) => interactions.For("sample/items", target).BuildMenu();
}
```

Slash-delimited paths form real submenus. Use `Create/...` for creation commands rather than putting drawn separators or fake hierarchy into a label. `separatorBefore` separates adjacent visible groups; the first visible item in a menu never gets an orphaned leading separator.

For dynamic choices, derive from `EditorMenuSource` and build entries through `EditorMenuBuilder`. A static attribute and a dynamic source are alternative ways to contribute a placement; do not register the same action/position twice. An action's `Query` determines visibility, availability, checked state and dynamic title.

## Share keyboard and toolbar resolution

Shortcut labels and dispatch use the same resolved registration. An action can have several distinct gestures, all dispatchable; the menu displays the first applicable gesture. Exact-area gestures override that registration's global shortcuts. Duplicate gestures in one effective area and equally specific conflicting actions are rejected while building the candidate catalog.

Toolbar models are immutable and contain semantic icons, order, tooltip and action state. Checked state selects the active icon, and a nonempty dynamic display name replaces the static tooltip. Toolbar actions require no target or argument; placement cannot cross an action's declared exact area. The presentation backend maps semantic icons to glyphs.

## Handle operations spanning frames

Dispatch the registered action with its typed arguments. When execution returns a running result, retain its operation ID and query the operation until it completes or fails. Route cancellation through the operation's owner. A view closing or losing focus must release any input or presentation resources it owns.

Asset opening follows this same path: File Browser identifies a source entry and delegates a stable semantic action such as `editor/open` to its asset owner. Double-click and the menu therefore share execution. Add an asset-specific contribution rather than another renderer type switch.
