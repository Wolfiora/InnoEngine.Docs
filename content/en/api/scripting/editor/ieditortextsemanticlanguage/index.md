---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.9615b16a6fd7c73f9177b8597591dad223fb2782aca89b929e4108eceb1940bc
symbol: scripting:Inno.Editor.Core:T:InnoEditor.Core.IEditorTextSemanticLanguage
title: IEditorTextSemanticLanguage
kind: api
owners:
- Inno.Editor.Core
apiSurface: editor-script
sourceFingerprint: 06ceed996ba4950d8de25dbd8599fd46a9d4ba7ab439f25857f17ace45bb88cb
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

Implement this independently of `T:InnoEditor.Core.IEditorTextLanguage` to analyze without a synchronous pass. Until semantic analysis arrives, the Editor uses synchronous output if supplied, or displays the source without language highlighting.
