---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.a8e61ba94287cdc90c0d9b27c7d74988a129fe9e90fca56b45086578765a8089
symbol: engine:Inno.Editor.Avalonia:M:Inno.Editor.Avalonia.AvaloniaEditorDesktop.Run(System.String[],System.Func{System.String[],System.Threading.CancellationToken,System.Threading.Tasks.Task{System.Int32}},System.Boolean,System.Threading.CancellationToken)
title: AvaloniaEditorDesktop.Run
kind: api
owners:
- Inno.Editor.Avalonia
apiSurface: source-clr
sourceFingerprint: 7c218811c6f04d96ff746b0133f4cdecc5560565cff4c5207cd298e86260b942
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `arguments`:** The initial project and command-line options. An empty array opens the project launcher on startup.

**Parameter `runProject`:** Runs one project and returns after its resources retire.

**Parameter `showTemplateStatusIcon`:** Adds an Editor status icon on desktops that support template status icons.

**Parameter `cancellationToken`:** Requests cancellation of the Editor session.

## Returns

The Editor session's exit code.
