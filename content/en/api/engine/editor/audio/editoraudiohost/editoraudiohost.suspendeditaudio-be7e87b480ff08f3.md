---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.be7e87b480ff08f389f1856a69119d9091ca7bc4739ed55d76c1104916eac82a
symbol: engine:Inno.Editor.Audio:M:Inno.Editor.Audio.EditorAudioHost.SuspendEditAudio(Inno.Core.Execution.LifetimeScope)
title: EditorAudioHost.SuspendEditAudio
kind: api
owners:
- Inno.Editor.Audio
apiSurface: source-clr
sourceFingerprint: 21f6aa714a92f7577425f253ac8f19da8519b85c0197b037078aa66071b774e5
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `playResources`:** The active Play lifetime. It owns each acquired suspension immediately and removes only the Play suspension when retired, even if a later Edit session fails to suspend.
