# ios-sim-plugin

iOS Simulator CLI plugin and `SKILL.md` for AI coding agents (boot, install/launch, screenshot, tap/type/swipe, accessibility tree via `ax-helper-src`).

## Engineering & checks
- Keep CLI commands in `bin/`, Swift accessibility helper in `ax-helper-src/`, installer in `install.sh` / `installer/`, and agent docs in `SKILL.md` in sync.
- Simulator execution requires macOS/Xcode; do not fake passing iOS simulator checks on Linux.

## Git
- Commit only files you changed directly to `main`.
