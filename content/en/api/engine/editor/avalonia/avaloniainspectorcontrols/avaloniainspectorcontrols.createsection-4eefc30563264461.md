---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.4eefc30563264461637e998772173bd46f533fcb0cb531b96669d86325c951ab
symbol: engine:Inno.Editor.Avalonia:M:Inno.Editor.Avalonia.AvaloniaInspectorControls.CreateSection``1(System.String,``0,System.String,System.Boolean,System.Action{System.Boolean})
title: AvaloniaInspectorControls.CreateSection
kind: api
owners:
- Inno.Editor.Avalonia
apiSurface: source-clr
sourceFingerprint: 6a1fea123bfe3e2755084556cb8e645823bcad81dea0b7b9ae4802b176d048c7
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Type parameters

**Type parameter `TView`:** The Avalonia view base type, normally Control.

## Parameters

**Parameter `title`:** The foldout title.

**Parameter `body`:** The unparented foldout content.

**Parameter `tooltip`:** Optional explanatory text.

**Parameter `expanded`:** Whether the content starts expanded.

**Parameter `expansionChanged`:** An optional callback for the owner to remember the expansion state.

## Returns

An Inspector foldout containing the supplied body.
