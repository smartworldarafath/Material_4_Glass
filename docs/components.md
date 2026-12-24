# Component Reference

Every component in `dev.supergooey.materialglass.components` accepts:
- `colors` — drawn from one Material color family (primary container/accent by default)
- `appearance` — a `GlassAppearance` specifying `bevelWidth`, `extrusion`, `strength`, `aberration`, and `blurRadius`
- motion settings — spring specs exposed via the component's `…Defaults` object

## Available Components

| Component | Source File | Sandbox Name | Highlights |
| :--- | :--- | :--- | :--- |
| `GlassSplitButton` | `GlassSplitButton.kt` | `SplitButton` | Icon + label with trailing toggle in five Material sizes |
| `GlassButtonGroup` | `GlassButtonGroup.kt` | `ButtonGroup` | Connected toggles supporting single- or multi-select |
| `GlassIconButton` | `GlassIconButton.kt` | `IconButton` | Narrow, default, and wide refractive icon button |
| `GlassFabMenu` | `GlassFabMenu.kt` | `FabMenu` | Expandable menu whose items bead out from the anchor FAB |
| `GlassHorizontalFloatingToolbar` | `GlassFloatingToolbar.kt` | `FloatingToolbar` | 64dp floating pill bar that tucks its FAB in and out |
| `GlassMediaControls` | `GlassMediaControls.kt` | `MediaControls` | 96dp media controls; play shoots out replay & forward pills |
| `GlassRadialMenu` | `GlassRadialMenu.kt` | `RadialMenu` | Long-press radial fan menu with sticky sweep hit-testing |

## Launching Any Screen Directly

```sh
adb shell am start -n dev.supergooey.materialglass/.MainActivity --es scene <Name>
```

Valid `<Name>` values:
- **Scenes:** `Pinboard`, `Photos`, `MediaPlayer`, `Camera`, `Lineup`
- **Sandboxes:** `SplitButton`, `ButtonGroup`, `IconButton`, `FabMenu`, `FloatingToolbar`, `MediaControls`, `RadialMenu`
