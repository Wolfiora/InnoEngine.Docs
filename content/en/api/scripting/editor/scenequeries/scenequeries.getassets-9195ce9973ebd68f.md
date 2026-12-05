---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.9195ce9973ebd68f4155cfe370fd82f3a30d0f2f707c89e965968fbda69f86f3
symbol: scripting:Inno.Editor.Scene:M:InnoEditor.Scene.SceneQueries.GetAssets(System.Int32,System.Int32)
title: SceneQueries.GetAssets
kind: api
owners:
- Inno.Editor.Scene
apiSurface: editor-script
sourceFingerprint: abf98658fa8706e1f519193883a5e489685341c84d35f1569ece29d6c428da3d
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `offset`:** Non-negative number of assets to skip.

**Parameter `count`:** Maximum page size, from one through one thousand.

## Returns

Owned asset identities with property reference tokens and, for live scene assets, a separate opening target. Directories, uncataloged sources and types outside the current type generation are omitted.
