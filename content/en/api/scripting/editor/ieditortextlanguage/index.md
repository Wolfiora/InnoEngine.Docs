---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.5433dff914852149c59c92af7c14ad54ff7b36cbe11eca6457e7d90621a84a06
symbol: scripting:Inno.Editor.Core:T:InnoEditor.Core.IEditorTextLanguage
title: IEditorTextLanguage
kind: api
owners:
- Inno.Editor.Core
apiSurface: editor-script
sourceFingerprint: c163079705641119a75542ea694ea8bb2cfab2851d0306585ee69cc8bcbf4b08
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

Implement on an Editor text language extension whose stable identifier matches the document snapshot. An Editor module lifecycle is optional. Analysis runs on the owner thread; results must not carry references to compiler or extension instances. Use built-in or custom `T:InnoEditor.Core.EditorTextStyle` keys to classify source spans. Implement `T:InnoEditor.Core.IEditorTextSemanticLanguage` as well to refine this output asynchronously.
