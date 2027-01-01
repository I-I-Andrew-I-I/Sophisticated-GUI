# Sophisticated GUI — Changelog (2027.1+)

Summary changelog starting from **`2027.1-NeoForge`** containing the Modrinth short patch notes with links to the full detailed changelogs in [`changelogs/`](https://github.com/I-I-Andrew-I-I/Sophisticated-GUI/tree/main/changelogs).

---

## `2027.1-NeoForge` — Sophisticated GUI 2027.1 (NeoForge)
*Minecraft `1.21.1` • Loader: `NeoForge` (`21.1.229+`, Java `21`) • Release*
*Modrinth: [2027.1-NeoForge](https://modrinth.com/mod/sophisticated-gui/version/2027.1-NeoForge) • Full GitHub Notes: [`changelogs/2027.1-NeoForge.md`](https://github.com/I-I-Andrew-I-I/Sophisticated-GUI/blob/main/changelogs/2027.1-NeoForge.md)*

### ✨ New Features
#### ✅ 2026.8.5 _(Version not published for this loader)_
- **Finalized Config Screen Redesign:** Added icons to all Config options.

#### ✅ 2027.1
- **Multitasker Mode:** Open and interact with **1 to 4 equipped backpacks at once** across four panel positions, with an expandable **Dock Bar**, **Side Flaps**, directional move arrows, and active target selection for `Shift + Click` transfers.
- **Mod Support:** Added **JEI Support** and full **Mouse Tweaks** wheel integration (across backpack slots, container slots, and smart scroll fallthrough).
- **GUI & Colors:** Subtle changes to GUI textures and color palettes for better contrast consistency *(enable **Sophisticated GUI: Classic Colors** to restore the old colors)*.
- **Resource Packs Support:** Redesigned the theming system with modular sprites, `gui_theme.json` customization, and automatic text contrast protection, opening up support for third-party custom resource packs ([Resource Pack Template](https://github.com/I-I-Andrew-I-I/Sophisticated-GUI/tree/main/templates/sophisticatedgui-resourcepack-template)).
- **Settings:** Added **Backpack Switcher Arrows** toggle and moved **Quick Actions Footer** into **Settings** *(now out of experimental phase, supporting all backpack colors with a new **Settings** button)*.

### 🐛 Bug Fixes
- **Transfers & Interactions:** Added `Shift + Double-Click` to quick-move all matching items, fixed Void/Overflow upgrades clearing manually placed items, and improved Furnace and **Sophisticated Storage** transfers.
- **Sync:** Improved **Accessories** / **Curios API** slot detection.

*Note: Starting with this version, AI is also involved in asset creation, both partially and completely, alongside manually created assets.*
