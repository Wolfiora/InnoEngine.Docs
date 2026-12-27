---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.bc8e4d167b99923d7ee992086f95e9eb3d59d35dbdc0efc6c5bd8ff8cce5d33d
symbol: engine:Inno.Input:M:Inno.Input.InputActionFrame.#ctor(System.Int64,System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{System.String,Inno.Input.InputActionState}},System.Collections.Generic.IEnumerable{Inno.Input.InputActionEdge},System.Collections.Generic.IEnumerable{System.String})
title: InputActionFrame.Constructor
kind: api
owners:
- Inno.Input
apiSurface: source-clr
sourceFingerprint: 59acd940ca71dddb967edc489d7d63f4cdce64ba4549edfacbc0bb5a9a6866da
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
