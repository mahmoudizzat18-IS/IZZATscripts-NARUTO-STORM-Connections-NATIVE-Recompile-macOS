# Changelog

## v1.1 — 2026-11-30

### New
- **Render resolution up to 5K.** The game can draw at 1600×900 (the Switch's own size), 1920×1080, 2560×1440, 4K (3840×2160) or 5K (5120×2880). The default is 4K. On an M4 Max, 4K holds 60 FPS on the menus. 5K matches a 5K display and is best at 30 FPS.
- **Native 60 FPS, chosen in the launcher.** The **Frame rate** option switches between 60 and 30. At 60, the game draws twice as many frames while its own timing keeps movement, combat, chakra and the match timer at normal speed.
- **Graphics section in the launcher**, with these options:
  - **Render resolution**
  - **Texture filtering:** Game's own, 4×, 8× or 16×. Ground, walls and roads stay sharp at shallow angles.
  - **Texture sharpness:** Normal, Sharper or Sharpest. Finer texture detail at a distance.

### Fixed
- **Main menu, title screen and battle HUD were blank.** The game draws its menus and HUD with a separate UI engine, whose shaders weren't included in the app. They are now built into every app the builder makes.
- **Uneven frame pacing at 60 FPS.** Frame pacing is now held at 60. In fullscreen, a 75 Hz display switches to 60 Hz while the game runs.
- **Builds on an external (exFAT) drive** no longer stop at the pipeline archive step. macOS's hidden `._` files there are now skipped.

### Changed
- **The game is built with the current Mac host.** The game app now sits inside the launcher app, in `Contents/Helpers`. The launcher starts it with your settings, and your saves, keyboard bindings and launcher settings are kept.
- **The game has more memory.** It gets a larger heap than a Switch's (up to 6 GB), which the higher render resolutions need.
- **The builder sets up its own Python.** The build needs Python 3.12. If one is installed (Homebrew or uv), the builder makes a private environment with the modules it needs the first time it runs.
- **Output (upscaled) option removed.** The picture always goes to the display at its own resolution, the sharpest result.
- **Build Tools is smaller:** 168 MB instead of 652 MB. Shaders are built from your game files, so no prebuilt copies are shipped.

### Removed
- The old repair script for a black screen with sound (`Repair-Installed-Game.command`). The new build doesn't need it.

## v1.0 — 2026-11-24
- First release: a one-file Mac app that builds the game from your own EU base game, 1.7.0 update and DLC.
