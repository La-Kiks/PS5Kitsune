---
name: dotnet-avalonia-mvvm
description: Conventions for the PS5Kitsune C#/.NET + Avalonia MVVM code. Use when creating or changing Views, ViewModels, services, platform code, dependencies or tests in this repo.
---

Design reference: `docs/architecture.md` (guiding principles, platform rules, data layout). Read the section that touches your change.

## MVVM

- ViewModels are `sealed partial` classes on `ObservableObject` (CommunityToolkit.Mvvm): `[ObservableProperty]`, `[RelayCommand]`. Step pages derive from `StepRunViewModel`.
- No logic in code-behind (`*.axaml.cs`) except pure view concerns (focus, layout).
- Dependencies come through the constructor. Composition is done by hand in `App.axaml.cs` (root-independent objects) and `RootSession` (everything tied to a data root); pages are built by `PageFactory` and navigated with `Navigator`. Don't add a service locator or a container lookup inside ViewModels.
- UI-thread work goes through the dispatcher abstraction (`AvaloniaUiDispatcher`), dialogs through the dialog service, so ViewModels stay testable headless.

## Platform

- Nothing OS-specific outside `Platform.Windows` / `Platform.Linux`: no P/Invoke, registry or direct tool/Windows API call in `Core`, `App` or `Cli`. `Core` must build for `linux-x64`.
- No hard-coded `\` paths: `Path.Combine` and folders from `IPlatform`.
- Everything that depends on AnyPS5 (commands, options, paths, error patterns, hashes) lives in the profile, not in code.
- Never require admin rights or install anything system-wide; tools are portable, pinned and hash-checked.

## Dependencies

- Package versions live in `Directory.Packages.props` (central package management); project files reference without versions.
- License is GPL-2.0-only: every **shipped** dependency must be GPLv2-compatible (MIT, BSD, LGPL). **No Apache 2.0** in shipped code (that is why logging is NLog, not Serilog). Test-only dependencies (xUnit) are exempt.

## Build and tests

- `Directory.Build.props` enforces nullable, warnings as errors, `latest-recommended` analysis and code style in build: fix warnings, never suppress them to get green.
- Tests: xUnit v3, in `tests/<Project>.Tests`. ViewModel tests (in `PS5Kitsune.App.Tests`) use fakes (`Fakes.cs`) and Avalonia.Headless; no real game or network.
- `dotnet test --solution PS5Kitsune.slnx -c Release`
- Logging uses source-generated `LoggerMessage` extension methods (e.g. `logger.UpdateCheckFailed(ex)`), not `logger.LogX("...")`.

<!-- Add a rule here each time a review comment repeats itself. -->
