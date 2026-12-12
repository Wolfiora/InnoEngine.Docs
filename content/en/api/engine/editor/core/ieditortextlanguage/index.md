---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.895760ee2afac6fd45decfcbb6a9a63f6dc589bedc912a00b9bafe215fa2e91e
symbol: engine:Inno.Editor.Core:T:Inno.Editor.Core.IEditorTextLanguage
title: IEditorTextLanguage
kind: api
owners:
- Inno.Editor.Core
apiSurface: source-clr
sourceFingerprint: d716d9c2ab4c720afda38e652f7c72321f26bcf00b6c5a98ee253cc174b85a79
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

Implement on an Editor text language extension whose stable identifier matches the document snapshot. An Editor module lifecycle is optional. Analysis runs on the owner thread; results must not carry references to compiler or extension instances. Use built-in or custom `T:Inno.Editor.Core.EditorTextStyle` keys to classify source spans. Implement `T:Inno.Editor.Core.IEditorTextSemanticLanguage` as well to refine this output asynchronously.
