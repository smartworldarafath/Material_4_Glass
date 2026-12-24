# Contributing to Material 4 Glass

Thank you for helping improve **Material 4 Glass**!

## Guidelines

1. **Follow the Design Rules:** Before adding or modifying components, read [docs/appearance.md](docs/appearance.md) and [docs/motion.md](docs/motion.md). Keep all pieces inside one unified SDF surface, animate in layout/draw phases, and avoid mixing Material color families.
2. **Keep Gradle Green:** Verify your changes compile cleanly against Android 14+ (API 34) with `./gradlew :app:assembleDebug`.
3. **Never Commit Secrets:** Do not commit API keys, signing keystores, `local.properties`, or personal tokens.
4. **Pull Requests:** Fork the repository, create a feature branch, describe what you changed, and include screenshots or screen recordings for visual/motion tweaks.

## Upstream Attribution

Core component design and shader architecture originate from [Rahkeen/MaterialGlass](https://github.com/Rahkeen/MaterialGlass) under the MIT License.
