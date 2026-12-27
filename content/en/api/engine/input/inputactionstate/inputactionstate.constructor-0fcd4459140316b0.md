---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.0fcd4459140316b078b660346b17535ffcc6aab6c2d7767ca08c8d3f43c2a164
symbol: engine:Inno.Input:M:Inno.Input.InputActionState.#ctor(Inno.Input.InputActionKind,Inno.Core.Mathematics.Vector2,System.Boolean,System.Boolean)
title: InputActionState.Constructor
kind: api
owners:
- Inno.Input
apiSurface: source-clr
sourceFingerprint: 08840f524b367405de72e8dbd5fafea4f76703615a2d357c0ad19154d15c9af3
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `kind`:** Output shape declared by the action.

**Parameter `value`:** Final normalized value. Buttons are zero or one on X, while scalar axes use signed X.

**Parameter `pressed`:** Whether the action became active at least once during the frame.

**Parameter `released`:** Whether the action became inactive at least once during the frame.
