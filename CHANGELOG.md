# Changelog

## v1.3 — 2026-12-05

### New
- **Button layout: Switch or PlayStation.** A new option in the launcher's Gamepads section. PlayStation shows the game's own PlayStation icons everywhere: Cross, Circle, Square, Triangle, L1/R1/L2/R2, L3/R3, OPTIONS and the touchpad, in every menu, dialog and button hint.
- **Battle HUD and boss prompts in PlayStation icons too.** The battle gauge (ZL, ZR, A, X, L, R, Y, B) and the boss-fight button prompts only exist with Switch letters in the game, so the builder redraws them from the game's PlayStation icons, keeping their glowing, dark and plain looks.
- **Icons match the buttons.** A PlayStation pad's buttons work by position, like the icons: Circle (right) confirms and Cross goes back.
- **The touchpad press works** as the game's touchpad button (the Switch's −). Share / Create still works too.

### Notes
- The builder makes the PlayStation layout from your own game files during the build. No game art is included in the builder.
- The PlayStation layout adds about 3 GB to the app: a patched copy of the game's archives that hold the icons. Your game files are not changed.
- The first time you open a newly built app, macOS checks it for a minute or two before the launcher appears.

## v1.2 — 2026-12-05

### New
- **Requirements screen in the builder.** Press **Requirements** to see what the build needs, each with ✓ or ✗: Apple silicon Mac, Xcode, Metal toolchain, Homebrew, zstd, glslang, Python 3.12, the build's Python modules and your keys.
- **Install missing.** Opens Terminal and installs what is missing, asking before each step: Xcode (from the App Store), its license and first launch, the Metal toolchain, Homebrew, zstd, glslang, Python 3.12 and the build's Python environment.
- **Keys are picked in the builder.** If `~/.switch/prod.keys` is missing, **Install** asks for your `prod.keys` and copies it there.
- **Install checks the requirements first** and offers the installer when something is missing, instead of failing partway.
- **1280×720 render resolution** in the launcher, the fastest choice.

### Changed
- **No .NET needed.** The shader translator is a native program; the .NET SDK is no longer a requirement.
- **Built with the current Mac host**, the same game app as the 29 November Prebuilt, with the newer host fixes.
- **The launcher background** is the Storm Connections box art.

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
