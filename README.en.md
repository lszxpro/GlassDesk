[🇧🇷 Português](README.md) | 🇺🇸 **English**

# GlassDesk (v2.9 portable)

A portable Windows app that adds translucent Liquid Glass desktop widgets, a Dynamic Island, a compact Quick Launcher, and optional, reversible visual tweaks for the taskbar and system windows.

<!-- Replace with your preferred screenshot or remove the verification/ folder before publishing -->
![GlassDesk preview](verification/dashboard.png)

## What already works

### Widgets and profiles
- **Liquid Glass widget library**: includes Text & clock (Reference, Modern, Outline, Editorial, Terminal, and Engraved styles), Search bar (Brave by default or Google), Shortcut sidebar (up to 12 apps, folders, or HTTPS links), among others.
- **Free resizing**: drag edges and corners, or set exact dimensions from the context menu (`Dimensões exatas…`).
- **Layout profiles**: saves and restores widgets, positions, sizes, styles, and preferences in `%LOCALAPPDATA%\GlassDesk\profiles`, automatically creating a backup (`Antes da troca`) before loading another profile.
- **Custom widget import (`.glasswidget.json`)**: import custom widgets with a live preview before adding them to the desktop. The `WidgetKit/` folder includes an AI creation guide (`GUIA_PARA_IA.md`), a sample widget (`exemplo-relogio.glasswidget.json`), and the validation schema (`glasswidget.schema.json`).

### Dynamic Island
- Optional floating bar that appears when the mouse approaches its saved position (or stays always visible).
- Displays time/date, GlassDesk's local music player, CPU/RAM, GlassDesk's focus timer, battery/power status, and custom text.
- Does not read notifications from other apps or auto-play audio.

### Compact Quick Launcher
- Minimal search bar centered above the taskbar on the monitor where the cursor is.
- Searches Start Menu apps, folders, up to 12 configurable favorites, and local Windows recent files/folders (optional; does not read file contents or include network paths).
- Optional web search via Brave or Google.

### Sound & network panel + optional Windows tweaks
All external system changes are off by default on fresh setups and revert automatically when disabled or when GlassDesk exits normally:
- **Liquid Glass quick panel**: volume and mute for the default output device, brightness on monitors supporting `WmiMonitorBrightness`, local network details (IP, DNS, link), and connecting to saved Wi-Fi networks.
- **Taskbar and windows**: rounded corners on the taskbar and non-maximized windows, native translucent blur for File Explorer and Windows Settings (with independent toggles and a one-click button to turn off all blur), plus a reversible Start button icon overlay.
- **GlassDesk Menu**: optional search menu for Start Menu shortcuts while keeping the native Start Menu intact.
- **Glass themes**: Wallpaper, Graphite, Ocean, Rose, and Ice.
- **Start with Windows**: optional toggle in the main panel to launch GlassDesk in the background on sign-in.

## Shortcuts and controls

| Shortcut / Action | What it does |
| :--- | :--- |
| `Ctrl + Alt + K` | Opens or closes the Quick Launcher (configurable) |
| `Ctrl + Alt + Space` | Opens or closes the GlassDesk Menu (when enabled) |
| `Arrow keys` / `Mouse wheel` | Navigates Quick Launcher results or saved networks |
| `Enter` | Opens the selected item or submits a search |
| `Esc` or click outside | Closes the Quick Launcher, quick panel, or GlassDesk Menu |
| `Left / Right arrows` | Adjusts volume inside the Liquid Glass quick panel |
| `Right-click` on a widget | Opens customization, search engine, and exact size options |

## How to run

### Requirements
- Windows with **.NET 10.0 Desktop Runtime** (`Microsoft.WindowsDesktop.App` 10.0.0).

### Portable setup
1. Download or extract this folder, keeping `GlassDesk.exe`, the `.dll`/`.json` files, and the `WidgetKit/` folder together.
2. Run `GlassDesk.exe`.
3. Use the main panel or the system tray icon to add widgets, enable the Dynamic Island, configure the Quick Launcher, or turn on optional Windows effects.

## Folder structure

- `GlassDesk.exe` / `GlassDesk.dll` — portable .NET 10 executable.
- `WidgetKit/` — AI widget creation guide, sample widget, and v1 JSON Schema.
- `LEIA-ME.txt` — detailed feature notes and changelog (versions 1.6 to 2.9, in Portuguese).

## Notes

- Transparency and blur effects use native Windows APIs without downloading third-party components.
- Brightness control in the quick panel is only enabled on monitors that expose `WmiMonitorBrightness`.
- If Windows Explorer restarts, re-enable the taskbar effects in the panel to attach to the new instance.
