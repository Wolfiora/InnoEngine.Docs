---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.c3e715056653aad7249c31177a967e9959ac0a23e4a41d52310e38981e129adf
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorModalAttribute.#ctor(System.String,System.String,System.Int32)
title: EditorModalAttribute.Constructor
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 2b6f5ee530643ef64074ea75ad9593ab1b2c419917982476b3636e8234dd5e88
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
