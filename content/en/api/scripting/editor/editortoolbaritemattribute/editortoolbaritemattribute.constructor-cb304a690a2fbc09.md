---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.cb304a690a2fbc09498897c7fea8bc8c38b6d02cdccf24198a43adb4b0de5b20
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorToolbarItemAttribute.#ctor(System.String,System.String,InnoEditor.Interactions.EditorToolbarIcon,System.String,System.Int32,InnoEditor.Interactions.EditorToolbarIcon)
title: EditorToolbarItemAttribute.Constructor
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 6da6eb4a08e79a4b42733f184600fda9bc5b399ce965f6cdbc37db7b3dcf7ca7
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `action`:** Stable action ID to invoke; the annotated presentation type does not implement the action.

**Parameter `area`:** The exact interaction area whose toolbar receives the action.

**Parameter `icon`:** The symbol shown while the action is not checked.

**Parameter `tooltip`:** The fallback tooltip shown when the action has no contextual display name.

**Parameter `order`:** The stable ordering value within the toolbar.

**Parameter `activeIcon`:** The symbol shown while the action is checked, or `F:InnoEditor.Interactions.EditorToolbarIcon.None` to retain `icon`.

## Exceptions

**Exception `T:System.ArgumentException`:** Thrown when `area` or `tooltip` is empty, or when `icon` is `F:InnoEditor.Interactions.EditorToolbarIcon.None`.

**Exception `T:System.ArgumentOutOfRangeException`:** Thrown when an icon value is not defined.
