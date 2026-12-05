---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.78bcaa3cea4940945242790fdf057b768f8b29ca303f1ffc81cc1c6e124db8f1
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorEditGesture.#ctor(InnoEditor.Interactions.IEditorActions,System.String)
title: EditorEditGesture.Constructor
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 50f6cbaab00c5aa1b5a27b4681c5a1723057b994f38c75705961502a9fdcf444
apiScope: Editor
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
