---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.ab60add683e2fb8cf7b5e103b867c2619f5c9e3a8431942979a5748fb64dc86a
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorActionResult.SuccessWithValues(System.Collections.Generic.IReadOnlyDictionary{System.String,System.String},Inno.Editor.Interactions.EditorObjectReference[])
title: EditorActionResult.SuccessWithValues
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: effb1ec2107a78567daacf66fc1b1c953e2dbdae6dbe742085ddd89b1a15e9cb
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `values`:** Named text values; keys must be nonempty and values must not be null. The dictionary is copied synchronously.

**Parameter `objects`:** Objects owning or produced by the operation; references are copied without retaining instances.

## Returns

An immutable completed result readable after plugin retirement.
