# Changelog

All notable changes to Quick Theme are documented here.

## [1.7.2-zh] - 2026-12-04

### 修改：合并浮窗主题开关

1. 改动文件：`UI/ThemeFlyoutForm.cs`
   - 将「应用主题」「系统主题」两行合并为单个「主题 / 应用与系统」开关，深色/浅色一键同时作用于应用与系统。
   - 浮窗高度由 364 缩至 308，强调色、计划状态与底部链接整体上移 56px，分隔线同步调整。
   - 原因：用户要求把浮窗里设置浅色的两个按钮合并成一个。
2. 改动文件：`Models/ThemeSetting.cs`、`App/ThemeController.cs`
   - 新增 `ThemeSetting.Both`，`ThemeController` 调用 `ThemeService.SetBothThemes(value)`。
   - 原因：让合并后的开关能同时写入两个注册表值。
3. 验证与备份：改动前整目录备份至同级 `quick-theme_bak_20261204_theme`；SDK 10.0.404 下编译 0 警告 0 错误；启动后进程存活、无错误输出。

## [1.7.1-zh] - 2026-12-04

### 新增：可关闭全局快捷键

1. 改动文件：`Models/AppSettings.cs`
   - 新增 `HotkeysEnabled`（默认 `true`），写入 `settings.json`，旧配置缺失该字段时自动沿用默认值。
   - 原因：需要持久化用户“关闭快捷键”的选择。
2. 改动文件：`App/Hotkeys.cs`、`App/QuickThemeApplicationContext.cs`
   - `Hotkeys` 构造函数接收启用状态；新增 `SetEnabled(bool)`，关闭时注销热键、开启时重新注册，注册冲突时返回失败并回滚。
   - 关闭状态下仍可编辑组合键，但不会注册；重新开启时按已保存组合键注册。
   - 原因：无需重启程序即可开关快捷键。
3. 改动文件：`UI/SettingsForm.cs`
   - 「快捷键」页顶部新增「启用全局快捷键」开关；状态栏显示启用/关闭结果，注册失败时回滚开关并提示。
   - 原因：给用户可见的开关入口。
4. 改动文件：`tests/QuickTheme.Tests/SettingsServiceTests.cs`
   - 增加 `HotkeysEnabled` 的序列化往返与默认值断言。
   - 原因：覆盖新配置项。
5. 验证与备份：改动前整目录备份至同级 `quick-theme_bak_20261204_hotkeys`；SDK 10.0.404 下编译主项目与解决方案均 0 警告 0 错误。测试执行在本会话被安全策略拦截，未重试；测试代码已通过编译。

## [1.7.0-zh] - 2026-12-04

### 汉化（简体中文）

1. 改动文件：`UI/ThemeFlyoutForm.cs`、`UI/SettingsForm.cs`、`UI/UpdateProgressForm.cs`、`UI/Dialogs.cs`、`UI/Controls/*`、`UI/AccentColors.cs`
   - 浮窗、设置窗口（常规/颜色/计划/快捷键/更新/关于六页）、更新进度窗、按钮、菜单、提示、辅助功能标签与颜色名称全部改为中文。
   - 原因：软件界面原为全英文，需完整汉化。
2. 改动文件：`App/TrayController.cs`、`App/QuickThemeApplicationContext.cs`、`App/UpdateCoordinator.cs`、`App/Hotkeys.cs`
   - 托盘菜单、气泡通知、更新/关于对话框、快捷键错误提示改为中文；品牌名 `Quick Theme` 与快捷键组合保持原文。
   - 原因：覆盖所有用户可见系统交互文案。
3. 改动文件：`Services/ScheduleOverrideService.cs`、`Services/UpdateService.cs`、`Services/RegistryStore.cs`、`Services/ThemeService.cs`
   - 计划状态描述、更新异常与更新脚本日志、注册表异常信息改为中文；日期格式由 `ddd HH:mm` 改为语言中性的 `MM-dd HH:mm`，避免英文星期缩写。
   - 原因：这些异常与状态文本会直接呈现在界面上。
4. 改动文件：`quick-theme.csproj`、`installer/quick-theme.iss`、`tests/QuickTheme.Tests/ScheduleOverrideServiceTests.cs`
   - 程序集描述与安装器文案改为中文，安装器加入简体中文语言包；测试断言同步调整为中文前缀。
   - 原因：覆盖安装流程与元数据，保持测试通过。
5. 验证：本机仅有 .NET SDK 9，原工程目标为 `net10.0-windows`，因此在同级临时副本 `_buildcheck` 中把目标框架临时改为 `net9.0-windows` 后编译并运行测试。
   - 主项目编译：0 警告、0 错误；测试：99 通过、0 失败。
   - 原工程目标框架未改动；在装有 .NET 10 SDK 的环境可直接构建。
   - 改动前已整目录备份至同级 `quick-theme_bak_20261204`。

## [1.7.0] - 2026-11-10

### Added

- Accent color controls in the flyout and Settings: pick a Windows accent
  color, use the automatic wallpaper-based color, show it on Start and the
  taskbar, and show it on title bars and window borders
- Accent color submenu in the tray menu with automatic, quick colors, and a
  link to the full Colors settings
- CLI accent switches: `--accent "#RRGGBB"` and `--accent-auto`
- Improved accent accessibility, tooltips, disabled-state visuals, and
  high-contrast handling
- Tests for accent registry writes and CLI accent parsing

## [1.6.1] - 2026-11-09

### Added

- CodeQL code scanning and a WinForms smoke test for the settings and flyout windows
- Keyboard-accessible flyout footer links and schedule status
- Basic high-contrast palette support
- Required CI checks for the main branch

### Changed

- Improved screen-reader labels and keyboard navigation in the settings window
- Updated the Winget manifest and submission docs

## [1.6.0] - 2026-11-09

### Added

- Temporary schedule overrides from the tray menu: stay dark or light for one hour,
  keep the current theme until the next switch, or pause until tomorrow
- Active overrides and the next scheduled switch are shown in the flyout and Schedule settings
- Overrides persist across restarts and expire automatically
- Tests for override timing, expiration, and persistence; the suite is now 69 tests

### Changed

- Pausing the schedule clears an active temporary override
- Clicking an active override status in the flyout resumes the schedule

## [1.5.1] - 2026-11-09

### Added

- Winget manifest for `RiadBoussaid.QuickTheme`
- Winget manifest generator and submission workflow
- Dependabot configuration for GitHub Actions

### Changed

- Self-updates now verify the downloaded executable's version before applying it
- The updater backs up the current executable, verifies the replacement copy, and rolls back on failure
- Update failures are logged to `%LOCALAPPDATA%\Quick Theme\updater.log`

### Fixed

- The updater no longer leaves the app closed when the replacement executable fails to start

## [1.5.0] - 2026-11-09

### Changed

- Redesigned the settings window with a borderless flyout-style layout
- Added sidebar navigation for General, Schedule, Hotkeys, Updates, and About
- Replaced native inputs with rounded fields and pill buttons
- Added custom light and dark settings themes with matching typography and spacing
- Added inline validation for schedule times and coordinates
- Added an Open settings action in the Updates section

## [1.4.0] - 2026-11-09

### Added

- Sunrise/sunset scheduling using configurable latitude and longitude
- Configurable global hotkeys with capture and conflict feedback
- Hotkey shortcuts update in the tray menu when changed
- Tests for solar calculations and hotkey gesture parsing; the suite is now 39 tests

### Changed

- Fixed times remain the fallback when sunrise or sunset is unavailable
- Settings now include schedule mode, coordinates, and hotkey bindings

## [1.3.0] - 2026-11-09

### Added

- Daily light/dark schedule with configurable times, scope, and day selection
- Schedule pause/resume from settings and the tray menu
- Settings window for schedule, startup, update feed, and about
- Theme presets: all dark, all light, and apps follow system
- Settings link in the flyout footer
- Schedule calculation tests, bringing the suite to 27 tests

### Changed

- Reorganized the project into `App/`, `Services/`, `Models/`, and `UI/`
- Split the application context, tray menu, theme actions, update flow, CLI, and
  single-instance handling into focused classes
- Renamed the namespace to `QuickTheme` and the flyout to `ThemeFlyoutForm`
- Added unit tests for settings, version comparison, CLI parsing, and scheduling

## [1.2.1] - 2026-11-09

### Changed

- Include the MIT license in portable packages and the installer
- Refresh GitHub Actions to their current major versions

## [1.2.0] - 2026-11-09

### Added

- Light flyout theme with System, Dark, and Light modes
- Persisted settings in `%APPDATA%\Quick Theme\settings.json`
- Update check, SHA-256-verified download, and self-update
- Update menu, About dialog, and startup update checks
- Self-contained single-file publish script
- Portable zip and per-user Inno Setup installer
- GitHub Actions build and release workflow

### Changed

- Flyout palette, menu, and custom controls now support light and dark modes
- Published builds include product/version metadata

### Fixed

- Stray pixels at the corners of custom-painted toggle controls
- Theme-change broadcasts no longer block the UI thread

## [1.1.0] - 2026-11-09

### Added

- Live refresh when Windows theme changes externally
- Global hotkeys `Ctrl+Alt+D` and `Ctrl+Alt+Q`
- Middle-click dark/light toggle
- Quick theme actions in the tray menu
- CLI commands `--dark`, `--light`, `--toggle`, and `--show`

## [1.0.0] - 2026-11-09

### Added

- Initial .NET 10 rewrite of the original Win10_Colors tray utility
- Dark flyout with app, system, and transparency toggles
- Tray icon, custom menu, single-instance handling, and Explorer restart
