---
# Identity metadata. Set once; other pages reference uid through contracts.
uid: extending.editor-widgets
kind: how-to

# Relation metadata. Name actual engine projects and page identities; validation rejects unknown values.
owners:
  - Inno.Editor.Avalonia
contracts:
  - extending.editor-panels

# Authoring metadata. Edit these fields and the text below.
title: Build consistent Editor controls
description: Describe panel, Inspector and drawer content with host-presented
  controls, or mount your own view with the Editor theme.
---
# Build consistent Editor controls

Editor extensions describe their content through `EditorPanelContent`. The host presents that description with the Editor's own controls and theme, so a script panel, a custom Inspector and a property drawer look like built-in panels without referencing a UI framework. A host extension that needs a control the builder does not offer mounts its own Avalonia view.

## Describe content with the builder

`EditorContentPanel` exposes the builder as `ui` inside `BuildContent`. Inspectors and property drawers receive one in their own `BuildContent`. Add items in display order:

| Member | Result |
| --- | --- |
| `AddLabel(text)` | A text label. |
| `AddButton(label, clicked)` | A button. The callback is queued for the next presentation frame. |
| `AddAssetReference<TAsset>(label, token, changed, owner)` | A field for a persistent asset reference. |
| `AddPropertyRow(propertyName)` | An existing host property row, placed in a custom scene Inspector layout. |
| `AddView<TView>(create)` | A view for the active presentation. |
| `UsePropertySection()` | Presents a property drawer as a full-width section titled by the host. |

Items can only be added while the content is being built. The builder is not a retained control tree: to change what is shown, let the panel close and reopen, or return `true` from `refreshOnSelectionChange` so the host rebuilds the content when the selection changes.

## Keep callbacks inside the visible interval

Button and asset-reference callbacks run on the Editor owner thread, and only while the visible interval that created them is still active. After the panel closes or the content is rebuilt, queued callbacks are discarded. Do not keep the builder, or anything created from it, for a later interval.

Change project data through shared Editor actions so the change participates in selection, History and reload. See [Register an action and menu](editor-actions.md).

## Reference assets by token

`AddAssetReference` shows the current reference and lets the user pick or clear it. `token` is the current `asset/{persistentID}/{typeID}` reference, or `null`. Only assets assignable to `TAsset` and visible from the reference owner can be selected. `changed` receives the selected token, or `null` when the field is cleared. Omit `owner` to use the view's default scope.

## Reuse host property rows

In a custom scene Inspector, `AddPropertyRow` places a row the host already knows how to draw. Pass the exact, case-sensitive property name, not its display label. The host keeps ownership of the field, its registered drawer, validation and edit History. A hidden or unknown property is omitted, as is every row in a presentation that has no host property rows.

## Mount your own view

`AddView<TView>` takes a factory that creates a new, unparented view for the visible interval. The factory receives a dispatcher; submit edits through it so the host can reject callbacks after retirement and track draft changes. Create the view and submit edits on the Editor owner thread. The host unmounts the view and disposes it if it implements `IDisposable`. A presentation that does not support `TView` omits the view.

A host extension that owns a whole panel can derive from `AvaloniaViewPanel<TView>` instead; see [Add an Editor panel](editor-panels.md).

## Use the Editor theme

A custom Avalonia view should take its colors and spacing from the Editor theme resources, for example `EditorPanelBrush`, `EditorControlBrush`, `EditorControlBorderBrush`, `EditorAccentBrush`, `EditorMutedTextBrush`, `EditorDisabledTextBrush` and `EditorErrorBrush`. Reference them with `DynamicResource`. Do not copy color values into the view.

A view from a reloadable assembly cannot register its own Avalonia properties or routed events, because those registrations can retain the retired assembly.

## Related guidance

- [Add an Editor panel](editor-panels.md) covers panel identity and lifecycle.
- [Customize the Inspector](inspectors.md) covers Inspector and drawer registration.
- [Resource ownership](../architecture/ownership.md) explains borrowing and retirement.
