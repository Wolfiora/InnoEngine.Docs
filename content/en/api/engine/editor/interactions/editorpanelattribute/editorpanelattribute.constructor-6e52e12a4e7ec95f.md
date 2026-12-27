---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.6e52e12a4e7ec95f978655cddd1e490396c1527456852aa749dcfca7474ed515
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorPanelAttribute.#ctor(System.String,System.String,System.Int32,System.Boolean,System.String,System.Boolean,Inno.Editor.Interactions.EditorPanelModes)
title: EditorPanelAttribute.Constructor
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 13ad67c9a30f8fb9364e0c2db0ea531b6cbb0b88786a4b92bbe52bcebe0aa7e7
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `id`:** The stable identity used for Panel-menu routing and reload-state retention.

**Parameter `title`:** The visible dockable-window title.

**Parameter `order`:** The stable panel and generated Panel-menu ordering value.

**Parameter `defaultOpen`:** Whether a newly discovered panel is visible before retained state is available.

**Parameter `menuPath`:** The optional slash-delimited category path under the generated `Panel` menu.

**Parameter `separatorBefore`:** Whether the generated toggle is preceded by a separator within its final menu category.

**Parameter `modes`:** The modes in which the host opens the panel's interactive content.

## Exceptions

**Exception `T:System.ArgumentException`:** Thrown when `id` or `title` is empty, or when `menuPath` contains an empty segment.

**Exception `T:System.ArgumentOutOfRangeException`:** `modes` is empty or contains undefined modes.
