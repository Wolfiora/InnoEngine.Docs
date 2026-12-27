---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.eecad2f439b7dfb78398e8fac95788d19fbc82a42141cef2d716703a225c4570
symbol: scripting:Inno.Input:M:InnoEngine.Input.InputActionState.#ctor(InnoEngine.Input.InputActionKind,InnoEngine.Mathematics.Vector2,System.Boolean,System.Boolean)
title: InputActionState.Constructor
kind: api
owners:
- Inno.Input
apiSurface: editor-script
sourceFingerprint: e0a31ae83ab89b4137d762b919f553040610ab930958e4e01c66422100b94d1d
apiScope: Runtime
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
