---
# Identity metadata. Set once; other pages reference uid through contracts.
uid: extending.editor-panels
kind: how-to

# Relation metadata. Name actual engine projects and page identities; validation rejects unknown values.
owners:
  - Inno.Editor.Core
  - Inno.Editor.Interactions
  - Inno.Editor.Avalonia
contracts:
  - architecture.ownership
  - manual.identity-and-missing
exampleMode: host
exampleProjects:
  - Inno.Editor.Interactions
  - Inno.Editor.Avalonia

# Authoring metadata. Edit these fields and the text below.
title: Add an Editor panel
description: Register a dockable panel and participate in the Editor's
  activation, drawing, state and retirement lifecycle.
---
# Add an Editor panel

An Editor panel is a discovered extension whose lifetime belongs to the Editor host. You provide its identity, content and owned state; the host creates the dockable window, attaches the extension, creates one view for each visible interval and retires the generation.

This guide describes the current host Editor and its Avalonia presentation. A public CLR member is not automatically available to Editor scripts. In particular, the host lifecycle entry points `Attach`, `Draw` and `Detach` are excluded from script projection.

## Prerequisites

Your extension assembly must participate in the current Editor's type discovery and product composition. Adding a class to an arbitrary assembly on disk does not load that assembly into the Editor. Use the existing host or plugin contribution that owns your extension.

Reference `Inno.Editor.Interactions` for the panel contract and `Inno.Editor.Avalonia` for the view host. Domain state and shared behavior should remain in their existing owners instead of moving into the panel.

## Declare a stable panel identity

Derive from `AvaloniaViewPanel<TView>` and apply `EditorPanelAttribute`. Choose an identity that remains stable when the display title changes. The identity is used for generated menu routing, visibility and state retention.

The following host-side panel shows one line of text. Compile it in an Editor extension assembly with the references above; it is not a standalone application or a runtime-script example.

```csharp
using Avalonia.Controls;
using Inno.Editor.Avalonia;
using Inno.Editor.Interactions;

[EditorPanel("sample.resource-notes", "Resource Notes", order: 600, menuPath: "Diagnostics")]
internal sealed class ResourceNotesPanel : AvaloniaViewPanel<TextBlock>
{
    protected override TextBlock CreateView(EditorContext context)
        => new() { Text = "Select a resource to inspect its owner." };
}
```

`CreateView` returns a new, unparented Avalonia control. A control that already has a parent is rejected. Optionally apply `IconAttribute` to give the panel an icon.

`menuPath` is a slash-delimited path beneath the generated **Panel** menu. Empty segments are rejected; surrounding segment whitespace is normalized. `separatorBefore` starts a visual group in the final category. `defaultOpen` applies before retained visibility is available.

The current extension generation supplies the menu's checked state from `isOpen`. Do not maintain a second visibility flag for the menu.

## Write a panel in an Editor script

An Editor script does not reference Avalonia. Derive from `EditorContentPanel` and describe the content in `BuildContent`; the host presents it with the Editor's own controls and theme.

```csharp
using InnoEditor.Interactions;

[EditorPanel("sample.resource-notes", "Resource Notes", menuPath: "Diagnostics")]
internal sealed class ResourceNotesPanel : EditorContentPanel
{
    protected override void BuildContent(EditorContext context)
    {
        ui.AddLabel("Select a resource to inspect its owner.");
        ui.AddButton("Refresh", () => { });
    }
}
```

`BuildContent` runs when the panel opens. A button callback is queued for the next presentation frame and runs only while that visible interval is still active. Override `refreshOnSelectionChange` to return `true` when the content is built from `context.queries`; the previous controls and queued callbacks are then discarded on each selection change, so keep independent state on the panel. `fillsPanel` lets the final view fill the panel and manage its own scrolling, and `opensInDocumentArea` places a new tab in the main document area unless a saved or user-selected placement exists.

Use shared Editor actions for project changes that participate in selection, History and reload.

## Let the host run the lifecycle

| Callback | Responsibility |
| --- | --- |
| `OnAttach` | Acquire panel-owned resources and subscribe through the appropriate owner. |
| `CreateView` or `BuildContent` | Create the content for one visible interval. The host calls it each time the panel opens. |
| `OnDetach` | Release subscriptions and owned resources, including partially completed attachment. |

`AvaloniaEditorPanel` seals `OnOpen`, `OnDraw` and `OnClose`. When the panel closes, the host moves focus out of the view, removes it from the window and calls `Dispose` on it if the view implements `IDisposable`. Own external subscriptions in the view and release them there.

Do not call `Attach`, `Draw` or `Detach` yourself from the extension. `Attach` rejects duplicate attachment. `Draw` rejects an unattached or not-ready instance. Detachment is idempotent after completion and also compensates a failed attachment.

If work is still active, detachment can report `RetirementPendingException`. Keep the panel and its dependencies alive, retain unfinished resources and avoid repeating completed cleanup on a later attempt. The host must retry retirement; it must not release the old generation underneath active work.

An ordinary draw failure closes and quarantines the failing instance for that generation. A pending retirement is not converted into an ordinary draw fault. Quarantine does not excuse a cleanup failure or permit a failed instance to continue capturing state.

## Keep the view owned by its interval

Do not keep a view, its controls or plugin instances for a later open interval or generation. Keep persistent identifiers for state that must survive replacement and resolve them through the owning service when needed.

A view from a reloadable assembly cannot register its own Avalonia properties or routed events, because those registrations can retain the retired assembly.

For asynchronous work, use the owning operation's cancellation and retirement protocol. Completion of an ordinary `await` does not establish that execution resumed on the UI owner thread.

## Choose layout behavior

- `useWindowPadding` defaults to `true`. Override it only when the panel deliberately owns edge-to-edge content spacing.
- `allowScrolling` defaults to `true`. A full canvas can return `false` and manage navigation inside its content.
- `initialSize` is an initial floating size in UI coordinates. Zero leaves native auto-sizing in control; a saved layout takes precedence.

Use the Editor theme resources for spacing and colors. Domain logic should not depend on a control instance or a window handle.

## Persist readable project state deliberately

Override protected `Capture(EditorState)` only when the panel owns project state that needs persistence. Panels using the base implementation do not enter state IO and do not create empty state sections. Visibility is persisted separately for every registered panel.

When capture is enabled, `Restore(EditorState)` runs after attachment and before replacement capture. Missing or incompatible values use the fallback supplied to `EditorState.Get`. Only successfully restored instances may capture subsequent state; reentrant discovery during restoration must not write default values over the saved document.

The current host coordinates readable sections and the dock layout in the same `editor.ini` document in the project root. Do not introduce another panel-settings file or a separate writer for that document. Unknown extension sections are retained when an extension is temporarily absent.

## Handle assembly replacement

Implement `IEditorPanelReloadState` only for presentation-neutral state that must transfer across an assembly reload. `CaptureReloadState` returns an immutable byte payload; `RestoreReloadState` consumes it in the replacement generation. The payload must not retain runtime objects, plugin instances or references into the retiring load context.

Reload state transfer and readable project persistence serve different lifetimes. Neither permits a raw native pointer, frame borrow or runtime identity to become durable project state.

## Verify the resulting behavior

Once the owning assembly is discovered, the panel should appear under its declared **Panel** category. Closing the window should update the generated menu check; reopening it should use the same registered identity.

Check attachment failure compensation, draw quarantine, detach retry, state restore/capture and generation replacement in the owning lifecycle tests. Presentation changes also need the appropriate UI coverage. A successful domain test does not certify native window interaction, and a simple style edit does not justify unrelated Build integration tests.

If the panel does not appear, inspect current diagnostics for discovery conflicts or construction failure. If it closes after drawing, inspect the original fault before trying to reopen it. Preserve the first failure rather than repeatedly creating new instances until one appears to work.

## Related guidance

- [Resource ownership](../architecture/ownership.md) explains borrowing and retirement.
- [Identity and Missing states](../manual/identity-and-missing.md) explains durable identity across replacement.
- [Customize Console presentation](customize-console.md) shows a change within an existing panel owner.
- [Read logs and diagnostics](../manual/editor/console.md) explains the distinction between event history and current problems.
