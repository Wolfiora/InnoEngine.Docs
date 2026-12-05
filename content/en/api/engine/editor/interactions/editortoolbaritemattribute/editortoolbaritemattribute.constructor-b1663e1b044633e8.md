---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.b1663e1b044633e85c9957387ade5a709776d5a3f87a0353946f66396a516020
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorToolbarItemAttribute.#ctor(System.String,System.String,Inno.Editor.Interactions.EditorToolbarIcon,System.String,System.Int32,Inno.Editor.Interactions.EditorToolbarIcon)
title: EditorToolbarItemAttribute.Constructor
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 1fd0dea36c1ae202b6735a4713192d652af05fbcbac84757ef94e9312c5ee044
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

**Parameter `activeIcon`:** The symbol shown while the action is checked, or `F:Inno.Editor.Interactions.EditorToolbarIcon.None` to retain `icon`.

## Exceptions

**Exception `T:System.ArgumentException`:** Thrown when `area` or `tooltip` is empty, or when `icon` is `F:Inno.Editor.Interactions.EditorToolbarIcon.None`.

**Exception `T:System.ArgumentOutOfRangeException`:** Thrown when an icon value is not defined.
