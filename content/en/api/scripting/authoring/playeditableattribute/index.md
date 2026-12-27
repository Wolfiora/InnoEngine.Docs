---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.3f49aa908d8246efc8a251dcb6aa487ba031bc9218910dfab6bf1bb6508585f4
symbol: scripting:Inno.Editor.Annotations:T:InnoEditor.Annotations.PlayEditableAttribute
title: PlayEditableAttribute
kind: api
owners:
- Inno.Editor.Annotations
apiSurface: editor-script
sourceFingerprint: 3ffd3568d9e0b177f080b91b1131f6901a53b757eb38a3a19bbf387bc7c08c42
apiScope: Authoring
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

Serialization permissions and Inspector visibility and read-only rules still apply. The getter must be free of side effects. The setter must affect only this member, including when it throws, and must accept a previously returned value to restore it after a preview or a failed batch. Do not use this attribute on setters that affect other scene state or perform external operations.
