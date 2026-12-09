---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.eac80aff2f010f2868dd7a7b79b341a80a062c642447610e41984c470d552f95
symbol: engine:Inno.Editor.Avalonia:T:Inno.Editor.Avalonia.AvaloniaEditorPanel
title: AvaloniaEditorPanel
kind: api
owners:
- Inno.Editor.Avalonia
apiSurface: source-clr
sourceFingerprint: 35492d85ed9769560a39a03ef4e1bc08ba6f416d7cf5c98f66074297ba881836
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

Declare `T:Inno.Editor.Interactions.EditorPanelAttribute` on the panel and optionally use `T:Inno.Editor.Annotations.IconAttribute` for its icon. Own external subscriptions in the view and release them in `M:System.IDisposable.Dispose`. Views cannot register plugin-owned Avalonia properties or routed events because those registrations can retain a retired assembly.
