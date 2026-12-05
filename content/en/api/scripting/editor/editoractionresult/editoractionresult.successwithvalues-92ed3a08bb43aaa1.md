---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.92ed3a08bb43aaa102372e700e898a27d1c2f0091260ea27a04eca99243cb212
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorActionResult.SuccessWithValues(System.Collections.Generic.IReadOnlyDictionary{System.String,System.String},InnoEditor.Interactions.EditorObjectReference[])
title: EditorActionResult.SuccessWithValues
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: cb658660bd25a1e7f9d27c46002ec997eb6589f304a59a9922d61f0100669171
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `values`:** Named text values; keys must be nonempty and values must not be null. The dictionary is copied synchronously.

**Parameter `objects`:** Objects owning or produced by the operation; references are copied without retaining instances.

## Returns

An immutable completed result readable after plugin retirement.
