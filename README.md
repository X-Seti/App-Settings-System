# Global App System Settings
<!-- Updated: December 18 2026 - App Settings v119: desktop theme import / export, gallery, demo window, window gadgets, Plasma styles, glass, build numbers -->

A reusable theming, settings and panel effects system for PyQt6 applications, which also makes themes for
the Linux desktop: KDE, Plasma, Qt, Kvantum, GTK, Metacity / Marco and xfwm4.
Used by IMG Factory 1.6 and all its workshops (COL, TXD, Model, DP5, Radar, Map and more).

---

## Overview

`apps/utils/app_settings_system.py` and its helpers in `apps/utils/depends/` give any PyQt6 application:
themes (create, save, load, apply), fonts and sizes, button and progress bar styles, panel effects,
see-through windows with glass, localisation, and a frameless settings dialog with live previews.

The same themes can be exported to the desktop, and desktop themes imported, so a tool and the
desktop around it can match.

---

## Features

### In your tools
- **Themes** - 46 bundled; create, save, load, delete; full colour editor with live preview
- **Theme Gallery** - previews of your themes and every desktop theme found on this computer; search, light / dark filter, Use This
- **Demo Window** - every control, window part and display option on one page, for any theme or your unsaved changes
- **Fonts and Sizes** - one row per font (family, size, weight, font file); pixel sizes for 20 parts of the window
- **Button Styles** - 11 styles: Flat, Gradient H / V / 45, Banded (Win ME), Zen, Indented, Bump, Amiga WB, Half-shine, Shadow-dark
- **Progress Bar Styles** - 8 styles, colours and height; text centred and readable on any theme
- **Panel Effects** - fill, gradient (6 directions, 3 stops), pattern (9 styles), image (per panel or across the window)
- **Per-colour Transparency** - alpha column in the Colors tab for backgrounds, panels, ribbons, buttons, bars, rows, scrollbars, dialogs
- **See-through windows** - the desktop shows through, tinted with the theme
- **Glass** - textures over see-through windows: Frosted, Smudged, Water, Reeded, Pebbled, Rain, Gloss, Edge glow, with strength; KWin asked to blur behind (X11 / XWayland)
- **KWin blur** - blur strength, noise strength and on / off for the whole of Plasma, from the Glass group
- **Custom window gadgets** - frameless windows with the theme's own title bar and gadgets
- **Localisation** - auto-detect, 12 language stubs, date / number format
- **SVG Icon Provider** - theme-aware icons
- **Cross-platform** - Linux, Windows, macOS; Wayland and X11

### For the desktop
- **Import** - KDE / Plasma colour schemes, Kvantum, qt5ct / qt6ct, GTK 2 / 3 / 4, Oomox, Metacity / Marco, xfwm4, Emerald
- **Export** - KDE colours, Plasma style, Kvantum, qt5ct / qt6ct, GTK 3 / 4 (with libadwaita colour names), Oomox, Metacity / Marco, xfwm4
- **Window Gadgets** - give any KDE window decoration (Aurorae theme) other gadgets: built-in Plastik, Flat and Amiga styles, or gadgets taken from Aurorae and Emerald themes; live preview, fine tune sizes, import / export gadget sets, Use it now
- **Plasma Style** - panels, popups and tooltips in the theme's colours: see-through levels, blur, background contrast, adaptive, corners, outline, shadow; preview over your wallpaper; take the look of any Plasma style; keep it with the theme; Use it now

---

## Settings Dialog

Title bar: `[Menu] [Settings] | Global App System Settings - Build 23.119 | [i] [-] [ ] [x]`.
The Menu holds Theme gallery, Demo window, Import / Export theme, Window gadgets and Plasma style.

| Tab | Contents |
|-----|----------|
| **Colors** | Colour picker, per-colour transparency, theme list; Theme Actions: Save, Delete, Gallery, Demo, Import, Export, Window Gadgets, Plasma Style |
| **Fonts** | Family, size and weight for each font |
| **Sizes** | Pixel sizes for 20 parts: dock title bars, buttons and their icons, toolbars, inputs, check boxes, table rows and headers, tabs, status bar; workshops can keep their own |
| **Buttons** | Button style, live preview, tint, per-panel tint grid |
| **Panels** | Background (fill / gradient / pattern / image, transparency, see-through, Glass) and Gadgets side tabs |
| **Panel Test** | Panels drawn with the current effects |
| **Gadgets** | Push buttons, sliders, ticks, scroll bars, splitters |
| **Shadows** | Shadow depth and colour |
| **UI Management** | Group, scrollbar and list components; progress bar styles |
| **Interface** | Button display mode, custom window gadgets, corner resize, toolbar / status bar / menu |
| **Style** | UI style preset: Default or Amiga Workbench (theme and Topaz fonts) |
| **Localisation** | Language, date and number formats |
| **Debug** | Debug mode, log level, categories |

---

## File Structure

```
App-Settings-System/
├── launch_settings.py                     # Standalone launcher
├── buildscript.py                         # PyInstaller build for this platform
├── apps/
│   ├── utils/
│   │   ├── app_settings_system.py         # AppSettings, SettingsDialog, apply_theme_to_app, panel effects
│   │   └── depends/
│   │       ├── appsys_ui_func.py          # Tabs
│   │       ├── appsys_logic_func.py       # Loading and saving controls
│   │       ├── appsys_win_func.py         # Title bar, menu, window
│   │       ├── appsys_demo_func.py        # Demo Window
│   │       ├── appsys_gallery_func.py     # Theme Gallery, import / export dialogs
│   │       ├── appsys_theme_read.py       # Desktop theme readers
│   │       ├── appsys_theme_write.py      # Desktop theme writers
│   │       ├── appsys_kvantum_write.py    # Kvantum writer
│   │       ├── appsys_gadgets.py          # Window gadget sets, swap, install
│   │       ├── appsys_gadgets_func.py     # Window Gadgets dialog
│   │       ├── appsys_plasma_style.py     # Plasma style writer / reader
│   │       ├── appsys_plasma_func.py      # Plasma Style dialog
│   │       ├── appsys_glass.py            # Glass textures, blur request, KWin blur settings
│   │       ├── appsys_glass_func.py       # Glass group
│   │       └── appsys_panel_test_func.py  # Panel Test tab
│   ├── methods/                           # Shared helpers (fonts, icons, title bar, ui_style ...)
│   └── themes/*.json                      # 46 bundled themes
└── depends/App_System_Setting_Svg_icons.py
```

### Where things are saved
| What | Where |
|------|-------|
| Settings | `apps/appfactory.settings.json` (in the code folder - to move before a stand-alone release) |
| Themes | `apps/themes/<name>.json` |
| Imported gadget sets | `~/.local/share/app-settings-system/gadgets/` |
| Window decorations made by Window Gadgets | `~/.local/share/aurorae/themes/` |
| Plasma styles made by Plasma Style | `~/.local/share/plasma/desktoptheme/` |
| KWin blur settings | `~/.config/kwinrc` `[Effect-blur]` |

---

## Running

```bash
python3 launch_settings.py
```

Windows: download `App_Settings_System_Windows.zip` from the `windows-build` release, unzip, run `App_Settings_System.exe`.
Built by GitHub Actions on every push to main.

---

## Integration

### 1. Name your application

```python
App_name = "My Application"
```

### 2. Import

```python
from apps.utils.app_settings_system import (
    AppSettings, SettingsDialog, apply_theme_to_app,
    AppPanelEffect, apply_panel_effects
)
```

### 3. Initialise

```python
class MyApp(QMainWindow):
    def __init__(self):
        super().__init__()
        self.app_settings = AppSettings()
        apply_theme_to_app(QApplication.instance(), self.app_settings)
```

### 4. Open the Settings Dialog

```python
def open_settings(self):
    dialog = SettingsDialog(self.app_settings, self, main_window=self)
    dialog.themeChanged.connect(lambda name: apply_theme_to_app(QApplication.instance(), self.app_settings))
    dialog.exec()
```

### 5. Panel effects, see-through and glass

```python
apply_panel_effects(self, self.app_settings)   # after the theme; also turns see-through and glass on or off
```

### 6. SVG icons

```python
from apps.utils.depends.App_System_Setting_Svg_icons import IconProvider
self.icons = IconProvider(self, self.app_settings)
btn.setIcon(self.icons.settings_icon())
```

---

## Settings keys

### Panel effects
```python
cs = app_settings.current_settings
cs['panel_effect_type'] = 'gradient'           # fill, gradient, pattern
cs['panel_grad_dir'] = 1                       # V top to bottom
cs['panel_grad_stop1'] = '#1a1a2e'
apply_panel_effects(my_window, app_settings)
```

### See-through and glass
```python
cs['see_through']    = True                    # the desktop shows through (needs a compositor)
cs['panel_opacity']  = 45                      # 0-100, how solid the window tint is
cs['glass_texture']  = 'Water'                 # None, Frosted, Smudged, Water, Reeded, Pebbled, Rain, Gloss, Edge glow
cs['glass_strength'] = 40                      # 0-100
cs['glass_blur']     = True                    # ask KWin to blur behind (X11 / XWayland)
```

### Plasma style (kept with a theme, used by Export > Plasma)
```python
theme['plasma_style'] = {
    'panel_color': 'Window',                   # Window, Title bar, Accent
    'panel_opacity': 0.85, 'translucent_opacity': 0.55, 'popup_opacity': 0.92, 'tooltip_opacity': 0.92,
    'radius': 8, 'panel_radius': 0, 'border': 1, 'border_opacity': 0.25, 'shadow': 10,
    'blur': True, 'contrast': True, 'adaptive': True,
}
```

### Button styles
`flat`, `gradient_h`, `gradient_v`, `gradient_45`, `banded`, `zen`, `indented`, `bump`, `amiga_wb`, `half_shine`, `shadow_dark`

---

## Build numbers

The title bar shows `Build <App_release>.<App_file_version>`, e.g. **23.119**:

```python
App_release      = 23                          # raise by hand for each release
App_file_version = 119                         # must match Version: N at the top of the file
App_build        = f"{App_release}.{App_file_version}"
```

`tests/test_app_build.py` (IMG Factory) and `sync_app_settings.sh` refuse a build number that does not match
the file's version. Every IMG Factory tool uses the same pattern; a tool whose number lives in a helper file
names its main file in `App_version_file`.

---

## Keeping the copies in step

IMG Factory 1.6 (`apps/utils`) is the master copy. `sync_app_settings.sh` in IMG Factory copies it here and to
every tool that keeps its own copy; it never replaces existing themes and commits nothing.

---

## Known limits

- **Blur on native Wayland** - a Python program cannot ask KWin for blur there. Use the Glass or Better Blur DX
  KWin effect and add the tool's window class (shown in the Glass group) to its force blur list; it also gives
  water-like refraction.
- **Plasma styles** are drawn as plain rounded frames; textured panels of other styles are not copied, only their settings.
- **Window Gadgets** saves a copy of the decoration under a new name; the original is never changed.
- **Settings** are saved inside the code folder.

---

## Roadmap

- Global theme export: one KDE Global Theme with colours, application style, window decoration, Plasma style, icons and cursors
- Colours from the wallpaper (like pywal / matugen / KDE accent from wallpaper)
- Follow and set the desktop's light / dark preference (org.freedesktop.appearance color-scheme)
- Window gadget order and side (left / right), as KDE Window Decorations and GNOME Tweaks allow
- Window decorations from any theme, with a decoration editor and live preview; Emerald to Aurorae converter
- Bottom border as a status bar matching the title bar; tools' own status bar in the same glass
- Shadow on / off for the tools' own frames
- Per-tool themes (as Kvantum Manager does per application)
- Icon and cursor theme choice; icon recolouring to match a theme
- Font rendering: anti-aliasing, hinting, subpixel, DPI
- Interface behaviour (as qt5ct / qt6ct): double-click interval, wheel scroll lines, icons in menus, dialog button order, file dialog
- Inactive window colours (fade, tint, contrast)
- Terminal and other app colours (Konsole, Alacritty, kitty, Xresources)
- Readability check: contrast warnings and a colour-blind preview
- Get New: browse and share themes on the KDE Store
- Green MATE theme from the old desktop; Emerald export
- Stand-alone release: settings out of the code folder, theme changed signal on AppSettings, remove debug prints and test themes

---

## Requirements

- Python 3.10+
- PyQt6 (with QtSvg), numpy, Pillow, mss (see requirements.txt)
- KDE Plasma for Window Gadgets, Plasma Style and KWin blur (themes are still saved without it)

---

## Applications Using This System

- **IMG Factory 1.6** - GTA modding suite (IMG, TXD, COL, DFF, IPL, IDE)
- **COL, TXD, Model, DP5, Radar, Map, Timecyc, Paths, Vehicle, Ped, Zon, Water, Hex, Terrain, Capture, Retro GTA Workshops**
- **Model Viewer, Media Archival Workshop, Multi Emulator Launcher, Visual Retro Emulator, AI Workshop, RW CoreFramework, Morosa SubSystem**

---

See [CHANGELOG.md](CHANGELOG.md) for full history.
