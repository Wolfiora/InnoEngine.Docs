---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.df881c3ae36b0b302c76ef70d1eef4baa8db8f483d3c57a797ea7bd0659e16cc
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorContext.#ctor(System.String,Inno.Editor.Core.EditorKeyboardPolicy,System.String)
title: EditorContext.Constructor
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 6bde72dbe8f06ad260ad480a8473985420582da98bb06238cf3f7498e2a9c04b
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
