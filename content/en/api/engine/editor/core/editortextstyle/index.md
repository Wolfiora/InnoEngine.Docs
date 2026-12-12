---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.65583daef464ce72cd4c3c92ce05ce373ddbad66ab0db776e5af64139e138fd9
symbol: engine:Inno.Editor.Core:T:Inno.Editor.Core.EditorTextStyle
title: EditorTextStyle
kind: api
owners:
- Inno.Editor.Core
apiSurface: source-clr
sourceFingerprint: c83893a81778cb4100b35c923ea980b93f07fc71f2dea88ddf585e8eb13f7eb9
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

Language providers can declare their own immutable styles with a namespace-qualified key. Presentations can look up that key, then walk its fallback chain, before using the default text appearance.
