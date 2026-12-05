---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.f1491cf30f4f90c952d679b32e623c77d78c9a9a86cbda294865e416ffe65ad3
symbol: scripting:Inno.Editor.ProjectTests:M:InnoEditor.PlayMode.PlayTestContext.Input(InnoEditor.PlayMode.EditorRuntimeInput)
title: PlayTestContext.Input
kind: api
owners:
- Inno.Editor.ProjectTests
apiSurface: editor-script
sourceFingerprint: c2819de9a3303ba13ad919e2236d45c116d2aa311057db0f50871ee6afef25e9
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `input`:** The event or focus operation. Acquire focus with the current output generation before ordinary input.

## Exceptions

**Exception `T:System.ArgumentNullException`:** `input` is `null`.

**Exception `T:System.InvalidOperationException`:** The preview output is unavailable or stale, the test does not own virtual focus, or the preview scope has ended.
