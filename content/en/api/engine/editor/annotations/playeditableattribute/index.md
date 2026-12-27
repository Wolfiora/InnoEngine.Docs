---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.bd47e730e49c4f592b158b8c7ebe65288b76f8793759b1ffe6f4e795f38d7a7b
symbol: engine:Inno.Editor.Annotations:T:Inno.Editor.Annotations.PlayEditableAttribute
title: PlayEditableAttribute
kind: api
owners:
- Inno.Editor.Annotations
apiSurface: source-clr
sourceFingerprint: 7e8854e21672ec02b91390c561945ce6feb7565ca9084cf65961b3050011de53
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

Serialization permissions and Inspector visibility and read-only rules still apply. The getter must be free of side effects. The setter must affect only this member, including when it throws, and must accept a previously returned value to restore it after a preview or a failed batch. Do not use this attribute on setters that affect other scene state or perform external operations.
