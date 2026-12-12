---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.2a5b947f06402adad0fcf034294d006f1ff000753a352a548f13e63d27619bc0
symbol: scripting:Inno.Editor.Core:T:InnoEditor.Core.EditorTextStyle
title: EditorTextStyle
kind: api
owners:
- Inno.Editor.Core
apiSurface: editor-script
sourceFingerprint: 7e50bab3acb8052a7e3a573b55586aa43f1682277ad90a34b4ddfefabf8ef519
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

Language providers can declare their own immutable styles with a namespace-qualified key. Presentations can look up that key, then walk its fallback chain, before using the default text appearance.
