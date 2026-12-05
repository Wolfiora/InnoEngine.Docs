---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.d1372655817dce5a1afe826469f549e4edaac5b2959834ce1df49304493dc48c
symbol: scripting:Inno.Editor.PlayMode:M:InnoEditor.PlayMode.IEditorPreviewSessions.TryGetOutput(System.Guid,InnoEditor.Rendering.EditorPreviewHandle@)
title: IEditorPreviewSessions.TryGetOutput
kind: api
owners:
- Inno.Editor.PlayMode
apiSurface: editor-script
sourceFingerprint: 791f5ff4fb86d9ad8951cc7c8ef28e8e3df3fdc51498818473446a0263b68a17
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `previewID`:** The preview identity returned by capture or the start action.

**Parameter `output`:** Borrowed device-generation output; do not retain it after resize, preview retirement or device replacement. Draw through IEditorPreviewService. A submitted output may still be warming up.

## Returns

True when an active preview has an accepted output, otherwise false. Requires the workspace owner thread.
