---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.8732ebd15caa53a6aa30c6e1f2c5d19c6d39dbd6576cdeaecd080da568918dbe
symbol: engine:Inno.Editor.Core:T:Inno.Editor.Core.IEditorTextSemanticLanguage
title: IEditorTextSemanticLanguage
kind: api
owners:
- Inno.Editor.Core
apiSurface: source-clr
sourceFingerprint: 85d2c5629813db6fe972048964057aec8199232703b21d0fa9ad4ab8896ad032
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

Implement this independently of `T:Inno.Editor.Core.IEditorTextLanguage` to analyze without a synchronous pass. Until semantic analysis arrives, the Editor uses synchronous output if supplied, or displays the source without language highlighting.
