# RetroBar repository instructions

## Project summary

RetroBar is a single-project WPF/WinForms desktop application that replaces the Windows taskbar. It targets `net10.0-windows` and uses the ManagedShell package for shell integration, app bars, task enumeration, and notification-area services.

## Build and publish

- Open `RetroBar.sln` in Visual Studio or run `dotnet build RetroBar.sln` on a Windows host with the .NET 10 SDK.
- The build matrix in `.github/workflows/retrobar.yml` publishes:
  - architecture: `x64`
  - framework: `net10.0-windows`
  - installer and portable variants
- Publish using the checked-in profiles, for example:
  - `dotnet publish RetroBar\RetroBar.csproj -p:PublishProfile=x64 -f net10.0-windows`
  - `dotnet publish RetroBar\RetroBar.csproj -p:PublishProfile=x64-portable -f net10.0-windows`
- The CI publish command also sets `DebugType=None`, `DebugSymbols=false`, and an explicit publish directory.
- Windows 10 or Windows 11 is required; WPF/XAML and native shell APIs are not portable to Linux/macOS.
- There is currently no test project or test runner, and no separate lint/format command. Do not add a test invocation without a corresponding test project.

## High-level architecture

- `RetroBar/Program.cs` enforces a single app instance with a named mutex, enables per-monitor V2 DPI handling, and starts the WPF application.
- `RetroBar/App.xaml.cs` owns application startup/shutdown, initializes ManagedShell, loads language/theme dictionaries, and constructs `WindowManager`.
- `RetroBar/Utilities/WindowManager.cs` creates one `Taskbar` per selected monitor and recreates taskbars when display or display-related settings change.
- `RetroBar/Taskbar.xaml`/`.xaml.cs` is the main app-bar window. It composes start button, quick launch, task list, tray, clock, input-language switcher, drag/resize behavior, auto-hide, and fullscreen handling.
- `RetroBar/Controls/` contains reusable WPF controls. Code-behind controls generally integrate directly with ManagedShell services supplied through bindings or constructor properties.
- `RetroBar/Utilities/Settings.cs` is the JSON-backed, singleton settings model. `SettingsManager<T>` serializes it to `%LOCALAPPDATA%\RetroBar\settings.json` and migrates removed settings when `MigrationPerformed` is set.
- `RetroBar/Utilities/DictionaryManager.cs` dynamically merges language and theme `ResourceDictionary` files from built-in, custom AppData, and executable-adjacent locations.
- `RetroBar/PropertiesWindow.xaml.cs` and `NotificationPropertiesWindow.xaml.cs` are settings UI surfaces. User-facing text belongs in the language dictionaries, not directly in C# or XAML where it can be localized.

## Repository conventions

- Keep Windows shell behavior in `Utilities/` or the relevant control; keep app-bar lifecycle and cross-monitor coordination in `WindowManager`/`Taskbar`.
- Settings changes use `INotifyPropertyChanged`. Add new persisted settings with a private backing field and the `Set`/`SetEnum` helper, and react in the relevant `PropertyChanged` handler instead of adding ad hoc state.
- Settings are initialized lazily; property changes can be observed by both controls and application services. Be careful to unsubscribe event handlers in `Dispose`/`CustomClosing` paths.
- Theme dictionaries override resources from `Themes/System.xaml` and should be added as merged ResourceDictionaries. Theme names are matched to files under `RetroBar/Themes/`; custom themes are loaded from the RetroBar AppData directory or alongside the executable.
- User-visible strings use `DynamicResource` keys. Add keys to `RetroBar/Languages/English.xaml` and the other language dictionaries when adding translatable UI; languages are XAML ResourceDictionary files under `RetroBar/Languages/`.
- Theme-specific behavior is represented by resource keys, styles, and opt-in booleans rather than theme-name checks. Preserve `DynamicResource` and resource inheritance patterns in new theme work.
- The taskbar may be recreated because of theme, language, transparency, auto-hide, or display changes. Changes that cannot be applied to an already-open WPF window should route through `WindowManager.ReopenTaskbars()`.
- ManagedShell exceptions and diagnostics use `ShellLogger`; the app also has a managed-shell logger setup in `ManagedShellLogger` and a dispatcher-unhandled-exception restart/reporting path in `App`.
