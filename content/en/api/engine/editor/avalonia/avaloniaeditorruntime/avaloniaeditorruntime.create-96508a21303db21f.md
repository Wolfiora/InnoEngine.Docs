---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.96508a21303db21f3f90b28641edbff9fdd4b58092276af8095ffb09a82ba1d0
symbol: engine:Inno.Editor.Avalonia:M:Inno.Editor.Avalonia.AvaloniaEditorRuntime.Create(Inno.Adapter.Presentation.IPresentationContext,System.Func{System.Collections.Generic.IEnumerable{System.Object},Inno.Editor.Interactions.EditorInteractionRuntime},System.Action{System.String})
title: AvaloniaEditorRuntime.Create
kind: api
owners:
- Inno.Editor.Avalonia
apiSurface: source-clr
sourceFingerprint: 18e07870cefbda90316b499d4bad5b1e3009a84dfe2ceb1cac72f6696a32f863
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `presentation`:** The platform-owned Avalonia presentation context.

**Parameter `createRuntime`:** Creates the shared Editor interaction runtime with the presentation's services.

**Parameter `switchProject`:** Records the next project for the desktop after this session is retired.

## Returns

The presentation runtime owned by the Editor session.
