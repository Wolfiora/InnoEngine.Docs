---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.de7dd336663e12984c423495d8df93a6474899d09e6df7180f2cc539ba840e31
symbol: engine:Inno.Input.Runtime:M:Inno.Input.Runtime.InputBindingProcessor.Invoke(System.Single,System.String)
title: InputBindingProcessor.Invoke
kind: api
owners:
- Inno.Input.Runtime
apiSurface: source-clr
sourceFingerprint: c3c9b4e3101ebb44544ebdbaf009dddeb9bc71d32eb464895b155b920a5dcb95
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `value`:** The nonzero scalar after dead-zone rescaling. A processor is never asked to activate an idle control.

**Parameter `configuration`:** The binding's neutral authored configuration.

## Returns

A finite scalar, clamped to \[-1, 1\] before combination.

## Remarks

Runs synchronously on the owning runtime thread. The result must depend only on the two arguments. A failed invocation leaves the affected binding idle for the rest of the frame and reports a diagnostic.
