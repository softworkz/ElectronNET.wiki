
The ElectronNET.Core API provides comprehensive access to Electron's native desktop functionality through a .NET interface. This section documents all the available API classes and their methods, events, and usage patterns.

## API Classes

### Core Application Management
- **[Electron.App](App)** - Control your application's event lifecycle, manage app metadata, and handle system-level operations
- **[Electron.WindowManager](WindowManager)** - Create and manage browser windows, control window behavior and appearance
- **[Electron.Menu](Menu)** - Create application menus, context menus, and menu items with full keyboard shortcut support

### User Interface & Interaction
- **[Electron.Dialog](Dialog)** - Display native system dialogs for opening/saving files, showing messages and alerts
- **[Electron.Notification](Notification)** - Show native desktop notifications with custom content and actions
- **[Electron.Tray](Tray)** - Create system tray icons with context menus and tooltip support
- **[Electron.Dock](Dock)** - macOS dock integration for bounce effects and badge counts

### System Integration
- **[Electron.Shell](Shell)** - Desktop integration for opening files, URLs, and accessing system paths
- **[Electron.Clipboard](Clipboard)** - Read from and write to the system clipboard with multiple data formats
- **[Electron.Screen](Screen)** - Access display and screen information for responsive layouts
- **[Electron.NativeTheme](NativeTheme)** - Detect and respond to system theme changes (light/dark mode)

### Communication & Automation
- **[Electron.IpcMain](IpcMain)** - Inter-process communication between main process and renderer processes
- **[Electron.HostHook](HostHook)** - Custom host hook functionality for advanced integration scenarios
- **[Electron.GlobalShortcut](GlobalShortcut)** - Register global keyboard shortcuts that work even when app is not focused
- **[Electron.AutoUpdater](AutoUpdater)** - Handle application updates and installation processes

### System Monitoring
- **[Electron.PowerMonitor](PowerMonitor)** - Monitor system power events like sleep, wake, and battery status


## API Relationships

### Window and Dialog Integration
- Use `BrowserWindow` instances as parent windows for dialogs
- Dialogs automatically become modal when parent window is provided
- Window events coordinate with application lifecycle events

### IPC Communication
- `IpcMain` handles communication from renderer processes
- Use with `Electron.WindowManager` for window-specific messaging
- Coordinate with `Electron.App` events for application-wide communication

### System Integration
- `Shell` operations work with file paths from `Dialog` operations
- `Screen` information helps create properly sized windows
- `Notification` and `Tray` provide complementary user interaction methods

## 🚀 Next Steps

- **[Electron.App](App)** - Start with application lifecycle management
- **[Electron.WindowManager](WindowManager)** - Learn window creation and management
- **[Electron.Dialog](Dialog)** - Add file operations and user interactions
- **[Electron.Menu](Menu)** - Implement application menus and shortcuts

## 📚 Additional Resources

- **[Electron Documentation](https://electronjs.org/docs)** - Official Electron API reference
- **[Getting Started](ASP.Net)** - Development setup guides
- **[Migration Guide](Migration-Guide)** - Moving from previous versions
