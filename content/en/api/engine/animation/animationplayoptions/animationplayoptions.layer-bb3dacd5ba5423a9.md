---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.bb3dacd5ba5423a99765563da04e19303a1e43f38838894fc7e98848116e11fa
symbol: engine:Inno.Animation:P:Inno.Animation.AnimationPlayOptions.layer
title: AnimationPlayOptions.layer
kind: api
owners:
- Inno.Animation
apiSurface: source-clr
sourceFingerprint: 1be4b9f12d7a81c851b21e19bc44cd6eb3a1fcddb7319a8844a8565a858777d8
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

The highest layer supplying a binding wins. Numeric samples of the same kind blend by weight. On the same layer an extension sample takes precedence over numeric samples. Extension samples select the highest-weight instance, with ties retaining the first slot in the frame batch.
