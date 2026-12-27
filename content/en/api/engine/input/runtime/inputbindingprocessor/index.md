---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.dd8eb943f0c351ea67a1159a7d4595fcfb71dfb1985aa0010bf259e7c7151015
symbol: engine:Inno.Input.Runtime:T:Inno.Input.Runtime.InputBindingProcessor
title: InputBindingProcessor
kind: api
owners:
- Inno.Input.Runtime
apiSurface: source-clr
sourceFingerprint: ee2965998e821f3202191735437ebc07ea4c4d6e2d20729f9e6e2972b9c0353d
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
