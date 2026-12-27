---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.14f6f7b0446a38bb3284169c8b6958be447f89b4a028513dd9b33b39754a3acb
symbol: scripting:Inno.Input:M:InnoEngine.Input.InputActionFrame.#ctor(System.Int64,System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{System.String,InnoEngine.Input.InputActionState}},System.Collections.Generic.IEnumerable{InnoEngine.Input.InputActionEdge},System.Collections.Generic.IEnumerable{System.String})
title: InputActionFrame.Constructor
kind: api
owners:
- Inno.Input
apiSurface: editor-script
sourceFingerprint: 06ca5f8664ab0b957fb112258a5728b5dfc4bc1c8b10a610ad3c8f72b1fb5f35
apiScope: Runtime
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `frameIndex`:** The runtime frame that supplied the input.

**Parameter `actions`:** Unique action states keyed by stable action ID.

**Parameter `edges`:** Activation changes in evaluation order.

**Parameter `diagnostics`:** Input profile diagnostics from the evaluation.

## Exceptions

**Exception `T:System.ArgumentException`:** An action ID appears more than once.
