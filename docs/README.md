# Firefox 162+ — Polished UI Redesign

A modular, lightweight CSS customization system that makes Firefox look and feel significantly more polished and modern while maintaining its identity and blazing-fast performance.

## Folder Structure

```text
Firefox-css/
├── install.ps1                  <- Automated installer for Windows (PowerShell)
├── install.sh                   <- Automated zero-config installer for Linux & macOS
├── userChrome.css               <- Main browser chrome entry (imports only)
├── userContent.css              <- Content styles entry (about: pages, websites)
├── docs/                        <- Documentation & guides
└── modules/
    ├── 01-variables.css         <- Design tokens, dynamic theme vars, animations & accessibility (enabled)
    ├── 02-toolbar.css           <- Toolbar, compact mode, buttons
    ├── 03-tabs-urlbar.css       <- Tabs, audio pulse, containers, URL bar
    ├── 04-bookmarks-sidebar.css <- Bookmarks, folder popups, native vertical tabs & sidebar (enabled)
    ├── 05-menus.css             <- Panels, popups, downloads, tooltips, findbar (enabled)
    ├── 06-contextmenu.css       <- Context menu cleanup & styling (enabled)
    ├── 07-internal-pages.css    <- about: pages + PDF viewer
    ├── 08-websites.css          <- ChatGPT, GitHub, Reddit, Gmail
    ├── 09-extras.css            <- Fullscreen, scrollbars, PiP, Ctrl+Tab
    └── 10-foxone-features.css   <- Dynamic hover-reveal icons, floating find bar
```

## Features

### UI & Layout
- **Automated Installer**: 1-click zero-config `install.ps1` (Windows) and `install.sh` (Linux/macOS).
- **Dynamic Theme Matching**: Shared `--uc-theme-*` tokens bind bookmark dropdowns, nested submenus, right-click menus, arrow panels, tooltips, find bar, folder icons, and active highlights directly to the active Firefox theme (light, dark, or custom WebExtension themes like Pine).
- **Firefox 162+ Native Variable Contract**: Uses current `--panel-background-color`, `--panel-text-color`, `--panel-border-color`, `--toolbar-background-color`, and `--toolbox-background-color` variables with legacy fallbacks.
- **Cross-Platform Hardened**: Native styling on Windows 11 and Linux (Wayland/X11) with zero square window border artifacts on popups.
- **Compact & Ultra-Compact Modes**: Single-variable switch (32px or 28px).
- **Smooth Bookmarks Reveal & Polish**: Auto-hides bookmarks toolbar and slides down smoothly on hover, centers icon-only bookmarks symmetrically, tints dropdown folder icons & active chevrons with the theme accent, highlights open parent folders with a subtle inset bar, adds a clean `4px` gap between cascading submenus, and styles `Open All in Tabs` as a muted footer action.
- **Firefox 130+ Native Vertical Tabs**: Full styling for the revamped sidebar and native vertical tabs.
- **Modern Container Tabs**: Clean centered bottom pill indicators replacing harsh full-width top lines.
- **Spotlight Search Focus**: Inactive tabs subtly dim when the URL bar is focused.
- **Floating Find Bar**: Compact, elevated rounded find bar matching the active theme.
- **Rounded Menus & Panels**: 10px/12px rounded menus and panels with clean borders.
- **Clean Context Menus**: Clutter-free right-click menus matching the active theme and bookmark popup alignment.

### Animations & Performance (Near-Zero CPU/RAM)
- **100% GPU Composited**: Only `transform` and `opacity` are animated to eliminate layout reflows and stutter.
- **Condition-Gated Animations**: Animations run only when active (e.g. audio pulse only runs while sound is actively playing).
- **No Unaccelerated Blur**: Avoids heavy full-screen filters, ensuring 60+ FPS on Wayland and X11 compositors.
- **Tab Audio Equalizer**: Animated 3-bar pulse on `.tab-icon-overlay[soundplaying]`.
- **Linear Tab Loading Sweep**: Sleek gradient progress sweep on loading tabs.
- **Accessibility & Reduced Motion**: Automatically disables all animations when `prefers-reduced-motion: reduce` is detected.

### Internal Pages & Websites
- **about:config**: Rounded search box, cleaner table layout.
- **about:preferences**: Refined category sidebar and inputs.
- **about:support**: Cleaner tables and copy buttons.
- **about:downloads**: Rounded download cards and modern progress bars.
- **PDF Viewer**: Rounded toolbar action buttons.
- **Websites**: Dark mode and layout refinements for ChatGPT, GitHub, Reddit, and Gmail.

---

## Installation & Setup

### Method 1: Automated 1-Click Install

**On Windows (PowerShell):**
```powershell
.\install.ps1
```

**On Linux / macOS (Bash):**
```bash
./install.sh
```
The script automatically:
1. Detects your active Firefox profile directory.
2. Creates the `chrome` symlink pointing to this repository.
3. Automatically enables `toolkit.legacyUserProfileCustomizations.stylesheets` in `user.js`.
4. Backs up any existing `chrome` folder.

Once complete, simply restart Firefox!

---

### Method 2: Manual Installation

#### Step 1: Locate your Firefox Profile Folder
1. Open Firefox.
2. In the address bar, type `about:support` and press **Enter**.
3. Under **Application Basics**, find **Profile Folder** (or **Profile Directory**) and click **Open Folder** / **Open Directory**.

#### Step 2: Place the Files
1. Inside your profile directory, create a folder named `chrome` (in lowercase) if it doesn't exist.
2. Symlink or copy `userChrome.css`, `userContent.css`, and the `modules/` folder directly into that `chrome/` directory.

#### Step 3: Enable Custom Stylesheets in Firefox
1. In Firefox, open **`about:config`**.
2. Click **Accept the Risk and Continue**.
3. Search for:
   ```text
   toolkit.legacyUserProfileCustomizations.stylesheets
   ```
4. Set it to **`true`**.

#### Step 4: Restart Firefox
Close all Firefox windows and relaunch Firefox.

---

## How to Customize

Open [`modules/01-variables.css`](../modules/01-variables.css) to adjust any design tokens:

```css
:root {
  --uc-tab-height: 28px;        /* Ultra compact */
  --uc-animation-multiplier: 0; /* Turn off all animations */
  --uc-accent-color: #0078d4;   /* OS/custom accent override */
  --uc-bm-popup-text-max-width: 260px; /* Popup label truncation */
}
```

Theme surfaces and accents (`--uc-theme-surface`, `--uc-theme-surface-overlay`, `--uc-theme-fg`, `--uc-theme-border`, `--uc-theme-accent`) automatically follow your active Firefox theme.

To enable or disable individual modules, open [`userChrome.css`](../userChrome.css) or [`userContent.css`](../userContent.css) and toggle the `@import` comments:

```css
/* Enable Toolbar customizations */
@import url("modules/02-toolbar.css");

/* Disable context menu styling */
/* @import url("modules/06-contextmenu.css"); */
```

> **Note:** Enabling `06-contextmenu.css` also activates context menu item cleanup (hiding items like Close Tab, Reload Tab, Duplicate Tab, Bookmark Link, etc.). Comment out individual selectors in `modules/06-contextmenu.css` to keep any item visible.

---

## Troubleshooting

| Problem | Solution |
|---|---|
| No changes visible | Ensure `toolkit.legacyUserProfileCustomizations.stylesheets` is `true` in `about:config` (or run `.\install.ps1` / `./install.sh`), then restart Firefox |
| Bookmarks bar not showing on hover | Right-click the toolbar and set **Bookmarks Toolbar -> Always Show** (Module 04 will handle auto-hiding) |
| Popup/menu color doesn't match theme | Confirm `01-variables.css`, `04-bookmarks-sidebar.css`, `05-menus.css`, and `06-contextmenu.css` are enabled in `userChrome.css` and restart Firefox |
| Square shadow behind popups | Use the updated `04-bookmarks-sidebar.css`, `05-menus.css`, and `06-contextmenu.css` which decouple `menupopup` / `panel` from `::part(content)` |
| Animations feel slow or disabled | Check system reduced-motion settings or adjust `--uc-animation-multiplier` in `01-variables.css` |
| Context menu items still showing | Clear Firefox startup cache: **Help** -> **More Troubleshooting** -> **Clear Startup Cache** |

---

## Compatibility

| Version | Status |
|---|---|
| Firefox 130 – 162+ (current) | Fully tested (native vertical tabs, sidebar revamp, and Firefox 162 panel/toolbar CSS variables) |
| Windows 11 / 10 | Fully tested and supported |
| Linux (GNOME / KDE / Wayland / X11) | Fully tested and hardened |
| macOS | Supported |
