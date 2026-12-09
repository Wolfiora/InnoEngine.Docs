---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.51478ba81c80232a0ad6fd34e374a4adb8f66007305f8894c062c53cde6659de
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorContext.#ctor(System.String,InnoEditor.Core.EditorKeyboardPolicy,System.String)
title: EditorContext.Constructor
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 82a22a32f5efc55f0de3414f9ba4c6e5ed5f51f1c00976570f446af76847a434
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `projectDirectory`:** The project root containing Assets and Library.

**Parameter `keyboard`:** The explicit immutable conventions selected by product composition.

**Parameter `initialLayoutDocument`:** An optional host-owned initial settings document, installed atomically only when `editor.ini` does not exist. Existing documents, including empty files, are preserved.

## Exceptions

**Exception `T:System.ArgumentNullException`:** The keyboard policy is null.

**Exception `T:System.ArgumentException`:** Thrown when `projectDirectory` is empty.

**Exception `T:System.IO.IOException`:** The current document cannot be read or its initial document cannot be installed.

**Exception `T:System.UnauthorizedAccessException`:** The caller cannot access or initialize the project settings document.
