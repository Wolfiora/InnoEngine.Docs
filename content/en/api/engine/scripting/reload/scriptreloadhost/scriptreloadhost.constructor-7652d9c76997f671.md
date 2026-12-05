---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.7652d9c76997f671262809f972681235b7e40bb6d0e1b56650796ed4b892f49f
symbol: engine:Inno.Scripting.Reload:M:Inno.Scripting.Reload.ScriptReloadHost.#ctor(Inno.Scripting.Reload.ScriptReloadOptions,Inno.Scripting.Compiler.ScriptCompiler,Inno.Assets.Pipeline.AssetPipeline,Inno.Plugins.Authoring.PluginEnvironment,Inno.Extensibility.Modules.ModuleHost,Inno.Core.Settings.ProjectSettingsStore,Inno.Scripting.Reload.IScriptReloadCoordinator,Inno.Core.Diagnostics.DiagnosticHub,System.Func{Inno.Scripting.Compiler.ScriptModuleDeployment,Inno.Extensibility.Modules.IModuleSource})
title: ScriptReloadHost.Constructor
kind: api
owners:
- Inno.Scripting.Reload
apiSurface: source-clr
sourceFingerprint: 3208126b8949b37994620adc84b1c76f3954d970feb48ca82bfd02419b214b16
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `options`:** The automatic compilation, debounce, and long-running warning policy.

**Parameter `compiler`:** The compiler that produces immutable candidate script generations.

**Parameter `assets`:** The authoring asset pipeline that supplies committed source artifacts.

**Parameter `plugins`:** The Plugin environment that owns active and candidate source generations.

**Parameter `modules`:** The module host that atomically activates compiled assemblies.

**Parameter `settings`:** The project settings store rebuilt with each committed Plugin generation.

**Parameter `reloads`:** The host-owned coordinator that commits dependent state together with script generations.

**Parameter `diagnostics`:** The host-owned diagnostic hub. This reload host owns and retires its activation reporter.

**Parameter `moduleSourceFactory`:** The composition-owned factory that chooses the loading policy for each immutable script module. It must return a fresh source without activating or publishing the module.

## Exceptions

**Exception `T:System.ArgumentNullException`:** Thrown when any required dependency is null.

**Exception `T:System.ArgumentOutOfRangeException`:** Thrown when the configured debounce duration is negative.
