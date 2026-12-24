# Architecture Overview

**Material 4 Glass** separates optical glass rendering, spring physics, component behavior, and demo scenes into clean, focused packages under `app/src/main/java/dev/supergooey/materialglass/`.

## Package Layout

| Package | Responsibility | Key Files |
| :--- | :--- | :--- |
| `glass/` | Core backdrop capture, SDF composition, AGSL shader, and optical parameters | `GlassScope.kt`, `GlassScopeNode.kt`, `GlassBackdrop.kt`, `GlassElementNode.kt`, `GlassShader.kt`, `GlassAppearance.kt`, `GlassCorners.kt`, `GlassShrink.kt` |
| `components/` | 7 interactive Material 3 Expressive × Liquid Glass UI controls and shared press physics | `GlassSplitButton.kt`, `GlassButtonGroup.kt`, `GlassIconButton.kt`, `GlassFabMenu.kt`, `GlassHorizontalFloatingToolbar.kt`, `GlassMediaControls.kt`, `GlassRadialMenu.kt`, `PressShape.kt`, `PressSpring.kt` |
| `scenes/` | Full-screen showcase scenes and dot-grid/video backdrops | `LandingScreen.kt`, `PinboardScene.kt`, `PhotosScene.kt`, `MediaPlayerScene.kt`, `CameraScene.kt`, `ComponentLineupScene.kt`, `DotGrid.kt`, `LoopingVideo.kt` |
| `playground/` | Interactive parameter sandboxes for live tuning of glass optics and springs | `Playground.kt`, `Controls.kt`, and one `*Playground.kt` per component |
| `ui/theme/` | Seed-driven MaterialKolor theme & typography setup | `Theme.kt`, `Type.kt` |

## Rendering Pipeline

1. **`GlassScope`** wraps a screen's backdrop content and floating glass overlay.
2. **`GlassBackdrop`** records the non-glass backdrop layer once per frame.
3. **`GlassElementNode`** registers every composable using `Modifier.glass(...)` along with its bounds, corner radii, tint, and optional `GlassGroup`.
4. **`GlassShader`** compiles the AGSL `RuntimeShader`, combining all registered shapes into a single smooth-union signed distance field (SDF), extruding beveled normals, applying refraction and chromatic aberration, and drawing the glass overlay above the backdrop.

## Related Documentation

- [Appearance Guide](appearance.md) — color families, shapes, sizing anchors, and glass defaults
- [Motion Guide](motion.md) — actor/reactor spring physics, travel-bell merging, and press formula
- [Component Reference](components.md) — usage summary and ADB launch commands
