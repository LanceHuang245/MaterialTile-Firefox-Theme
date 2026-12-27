# MaterialTile Firefox Theme

A lightweight, minimal Firefox CSS theme inspired by Material design, featuring floating rounded-tile tabs, compact toolbars, full Tab Groups support, and zero external assets.

## Features

- **Zero external assets**: Only two self-contained CSS files (`userChrome.css` + `userContent.css`, ~90 KB total) — no bundled fonts, no custom SVG icon packs, no `@import` chains.
- **Floating rounded-tile tabs**: 10px rounded floating cards with subtle elevation and breathing room, clean native Firefox icons unified to 15px, and no distracting click ripples.
- **Horizontal & Vertical Tabs**: First-class support for both horizontal and vertical tab strips (expanded and collapsed icon-only states), with matching backgrounds and flat content edges (`border-radius: 0`).
- **Native Tab Groups fixes**: Continuous unbroken group indicator lines across inactive, hovered, and active tabs, clean group collapsing, and working tab drag-and-drop on Firefox 162+.
- **Compact chrome**: Tightened address bar (`32px`) and bookmarks bar (`26px`), aligned URL bar indicators, spacious downloads panel with readable progress bars, and clean text-only main menu.
- **System font stack**: Uses `Inter` when installed, with graceful fallback to `system-ui`, `-apple-system`, `"Segoe UI"`, and `sans-serif`.
- **Light & Dark mode**: Automatically adapts to `prefers-color-scheme`.

## Installation

1. Open `about:config` in Firefox and set:
   ```
   toolkit.legacyUserProfileCustomizations.stylesheets = true
   ```
2. Open `about:support`, click **Open Folder** next to **Profile Folder**.
3. Clone or copy this repository into the `chrome` directory inside your profile folder:
   ```bash
   git clone https://github.com/LanceHuang245/MaterialTile-Firefox-Theme.git chrome
   ```
4. Restart Firefox.

## Credits

Built and heavily streamlined from MaterialFox styles, redesigned for modern Firefox (162+) with native icons, Tab Groups, and Vertical Tabs support.
