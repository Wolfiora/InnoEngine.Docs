---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.cc23adb5acdb0034a5002c8f00d1a0e654891892c096f2c146915e67cb2ebff3
symbol: engine:Inno.Editor.Avalonia:M:Inno.Editor.Avalonia.AvaloniaEditorDesktop.Run(System.String[],System.Func{System.String[],System.Action{System.String},System.Threading.CancellationToken,System.Threading.Tasks.Task{System.Int32}},System.Boolean,System.Threading.CancellationToken)
title: AvaloniaEditorDesktop.Run
kind: api
owners:
- Inno.Editor.Avalonia
apiSurface: source-clr
sourceFingerprint: cb2d826b77983d92b80403831610bdda4766384d048ec90abd68dc0f95839a23
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `arguments`:** The initial project and command-line options. An empty array prompts for a project on startup.

**Parameter `runProject`:** Runs one project and returns after its resources retire. The supplied callback records the next project before the active project requests its normal close.

**Parameter `showTemplateStatusIcon`:** Adds an Editor status icon on desktops that support template status icons.

**Parameter `cancellationToken`:** Requests cancellation of the Editor session.

## Returns

The Editor session's exit code.
