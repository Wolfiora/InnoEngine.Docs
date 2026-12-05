---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.571ff130501a89c48d2f1151390a2fabaa45975c58887e13181a91e8a3497d5e
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorEditGesture.#ctor(Inno.Editor.Interactions.IEditorActions,System.String)
title: EditorEditGesture.Constructor
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 6eecc61144763626351cf6b2963a84c83f003a36c45193142757388b14879d66
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `actions`:** The authoritative action owner, which must outlive the gesture's editing work.

**Parameter `name`:** The single history entry name published on successful commit.

## Exceptions

**Exception `T:System.InvalidOperationException`:** Another client owns an edit, or the workspace cannot begin a reversible operation.
