---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.4467c409b6e94e5aa1db4d3d2f3895058a35616f9613bbc84b0d72bb3b4bb6de
symbol: scripting:Inno.Editor.Interactions:P:InnoEditor.Interactions.EditorModule.blocksFollowingUpdates
title: EditorModule.blocksFollowingUpdates
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: f2c6c53f3b4803615378826501350c4dd4299f4b62f04d8474eb8dcd6c6c9d8c
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

A module may return `true` while completing a project-wide bootstrap or atomic transition that later modules must not observe partially. Panels and modals remain drawable.
