---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.c0aba794f1e85adc509fe2cfe5b4c67cfcb698d3e7f885ef40ee29deae2ddcb2
symbol: engine:Inno.Input:T:Inno.Input.InputActionState
title: InputActionState
kind: api
owners:
- Inno.Input
apiSurface: source-clr
sourceFingerprint: d91cedf4183aa799ece931f7961c31d75baacbb38543806beb0276394d9e581f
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
