---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.56764ee9abae7f7314e6fc6491f4df0d63d4926a2e212966e037b66fe4eb2f41
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorModalAttribute.#ctor(System.String,System.String,System.Int32)
title: EditorModalAttribute.Constructor
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: fa3def902dd5af1cb1c230769cf78351f813f72d1685b1f6c55eee7717a9b2a6
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `id`:** The stable identity used to retain modal transition state across refreshes.

**Parameter `title`:** The visible title rendered by the modal host.

**Parameter `order`:** The stable ordering value when multiple modals are visible.

## Exceptions

**Exception `T:System.ArgumentException`:** Thrown when `id` or `title` is empty.
