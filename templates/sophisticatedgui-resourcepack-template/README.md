# Sophisticated GUI — Resource Pack Template

Official starter template for creating custom resource packs for **Sophisticated GUI** on Minecraft `1.21.1` NeoForge (`2027.1+`).

## How to Use

1. Copy this `sophisticatedgui-resourcepack-template` folder into your Minecraft `resourcepacks/` directory (or zip its contents directly with `pack.mcmeta` at the root of the archive).
2. Edit only the sprites, `gui_theme.json` entries, or `font/icons.json` entries you want to customize.
3. **Delete any unmodified files** — omitted sprites or JSON fields automatically fall back to Sophisticated GUI's built-in defaults.

## Structure Overview

- `pack.mcmeta` / `pack.png` — Vanilla pack metadata (`pack_format: 34`) and pack icon.
- `assets/sophisticatedgui/gui_theme.json` — Colors, drop shadows, search box palette, slot overlays, toast styling, and configuration screen theme.
- `assets/sophisticatedgui/font/icons.json` — Font bitmap icon definitions used by the configuration screen (`textures/gui/config_icons/`).
- `assets/sophisticatedgui/textures/gui/sprites/backpack/` — Base grayscale/white tintable sprites (`panel_bg`, `panel_frame`, `slots` `54×54`, `upgrade_slot` `18×54`, `button`, `scrollbar_track`, plus `.png.mcmeta`).
- `assets/sophisticatedgui/textures/gui/sprites/icon/` — Shared button icons (`sort_*`, `quick_*`, `pagination_*`).
- `assets/sophisticatedgui/textures/gui/sprites/widget/` — Shared UI widgets (Dock Bar, Side Flaps, Switcher arrows, Search box, Toast, Scrollbar thumb, etc.).

## Optional Per-Color Un-Tinted Overrides

To replace textures for specific backpack colors without runtime tinting, create:

```text
assets/sophisticatedgui/textures/gui/sprites/backpack/colors/<color>/
```

Supported `<color>` folders (lowercase):
`default`, `white`, `orange`, `magenta`, `light_blue`, `yellow`, `lime`, `pink`, `gray`, `light_gray`, `cyan`, `purple`, `blue`, `brown`, `green`, `red`, `black`, `mixed_green`.

Supported files inside `<color>/`:
- `panel.png` (+ `panel.png.mcmeta` `nine_slice`) — replaces both `panel_bg` and `panel_frame`
- `slots.png` (`54×54`)
- `upgrade_slot.png` (`18×54`)
- `button.png` (+ `.mcmeta`)
- `button_hover.png` (+ `.mcmeta`)
- `scrollbar_track.png` (+ `.mcmeta`)

## Full Documentation

See the **[Resource Packs & Theming Wiki](https://github.com/I-I-Andrew-I-I/Sophisticated-GUI/wiki/Resource-Packs-and-Theming)** for the complete sprite specs, `gui_theme.json` schema, and WCAG contrast protection details.
