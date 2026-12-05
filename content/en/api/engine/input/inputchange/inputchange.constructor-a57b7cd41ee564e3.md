---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.a57b7cd41ee564e3cd0badd967515fc3c31aa407a510df98d5bed150a473b45c
symbol: engine:Inno.Input:M:Inno.Input.InputChange.#ctor(Inno.Input.InputChangeKind,Inno.Core.Input.KeyCode,Inno.Core.Input.MouseButton,Inno.Core.Mathematics.Vector2,Inno.Core.Input.KeyModifier,System.String,Inno.Core.Input.TextComposition,System.Boolean)
title: InputChange.Constructor
kind: api
owners:
- Inno.Input
apiSurface: source-clr
sourceFingerprint: 873aa483effdfe1ab3383247484432aa22bd2f8a3e3a0302591e8bf78aaca8f4
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `kind`:** The transition kind.

**Parameter `key`:** The physical key, when applicable.

**Parameter `button`:** The pointer button, when applicable.

**Parameter `position`:** Pointer coordinates for movement and button changes, or wheel delta for scrolling.

**Parameter `modifiers`:** Physical modifiers at the transition.

**Parameter `text`:** Committed text, when applicable.

**Parameter `composition`:** Uncommitted text for composition start or update.

**Parameter `repeat`:** Whether a key press is an auto-repeat.
