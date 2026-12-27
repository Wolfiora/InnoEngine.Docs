---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.406b243efe995136f0829ed6302652dea99da1f6edf922589395426932ae9d5f
symbol: engine:Inno.Editor.Avalonia:M:Inno.Editor.Avalonia.AvaloniaEditorRuntime.Create(Inno.Adapter.Presentation.IPresentationContext,System.Func{System.Collections.Generic.IEnumerable{System.Object},Inno.Editor.Interactions.EditorInteractionRuntime},System.Func{System.String,System.Threading.CancellationToken,System.Threading.Tasks.Task})
title: AvaloniaEditorRuntime.Create
kind: api
owners:
- Inno.Editor.Avalonia
apiSurface: source-clr
sourceFingerprint: 1e916d69b02597db0eb77f65e3b8d9c0a85004fe262206350d0a1bbf07941f47
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `presentation`:** The platform-owned Avalonia presentation context.

**Parameter `createRuntime`:** Creates the shared Editor interaction runtime with the presentation's services.

**Parameter `switchProject`:** Opens a project independently and completes when ready. A null callback disables the project picker.

## Returns

The presentation runtime owned by the Editor session.
