---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.c73697834d3e2497d7cea96d807a05bd986aba2e2b083c714eb50607b7e94a22
symbol: engine:Inno.Editor.PlayMode:M:Inno.Editor.PlayMode.IEditorPreviewSessions.TryGetOutput(System.Guid,Inno.Editor.Rendering.EditorPreviewHandle@)
title: IEditorPreviewSessions.TryGetOutput
kind: api
owners:
- Inno.Editor.PlayMode
apiSurface: source-clr
sourceFingerprint: 86ffc7eee373ab27b20c75bca415757b1a38f67c476c4f38ba029aa7d505bade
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
