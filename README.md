# IZZATscripts Connections Builder

A one-file Mac app that builds **Naruto x Boruto: Ultimate Ninja Storm Connections** as a native Apple silicon Mac app from your own game files.

The builder is attached to the [latest release](../../releases/latest) as `STORM-Connections-Builder.zip`. What changed in each version: [CHANGELOG.md](CHANGELOG.md).

**Highlights (v1.1):** render resolution up to 5K, native 60 FPS at the game's normal speed, a Graphics section in the launcher, and the main menu and battle HUD fixed.

> You must supply your own legally dumped game files and your own console keys. None are included.
![Builder](https://github.com/mahmoudizzat18-IS/IZZATscripts-Connections-Builder/blob/main/Builder.png?raw=true)
![Graphics](https://github.com/mahmoudizzat18-IS/IZZATscripts-Connections-Builder/blob/main/Graphic%20Option.png?raw=true)
![Controller](https://github.com/mahmoudizzat18-IS/IZZATscripts-Connections-Builder/blob/main/Controller%20Option.png?raw=true)
## Requirements

| Need | Details |
| --- | --- |
| Mac | Apple silicon (M1 or later) |
| macOS | A recent macOS with Metal 3 |
| Xcode | Full Xcode (not only the Command Line Tools), with the **Metal Toolchain** component installed |
| .NET | **.NET 10 SDK** (used by the shader translator) |
| Python | **Python 3.12 or newer** (`brew install python@3.12`, or `brew install uv`). The builder makes its own environment with the modules it needs the first time it runs |
| Disk space | About **20 GB** free for the build cache, plus room for the finished app |
| Keys | Your own `prod.keys`, placed at `~/.switch/prod.keys` |
| Game files (EU) | Base game `01005A20190A6000` (NSP, XCI, NSZ or XCZ) |
| | Update **1.7.0** (`v655360`), recommended |
| | Any DLC NSPs, optional |

### Installing the tools

1. Install **Xcode** from the App Store and open it once to accept the license.
2. Install the Metal Toolchain:
   ```bash
   xcodebuild -downloadComponent MetalToolchain
   ```
3. Install the **.NET 10 SDK** from https://dotnet.microsoft.com/download (or `brew install --cask dotnet-sdk`). A newer .NET SDK works too.
4. Install **Python 3.12** or newer:
   ```bash
   brew install python@3.12
   ```
5. Put your keys in place:
   ```bash
   mkdir -p ~/.switch && cp /path/to/prod.keys ~/.switch/prod.keys
   ```

## Building the game

1. Download `STORM-Connections-Builder.zip` from the release and unzip it.
2. Move **STORM Connections Builder.app** anywhere, for example to `/Applications`.
3. The first time, right-click the app and choose **Open** (it is signed only on your Mac, not by Apple).
4. Click **Browse** and select:
   - the EU base game,
   - the EU 1.7.0 update,
   - any DLC you want.
5. Click **Install**. The build runs and shows its progress. The first build takes a while and uses about 20 GB of cache in `~/Library/Application Support/Storm Connections Builder/work`.
6. When it finishes, the game is in `/Applications/Naruto x Boruto Ultimate Ninja Storm Connections .app`. If a copy was already there, it is kept as a backup beside it. Your saves and launcher settings are kept.

## The launcher

Open the game from Applications. The launcher opens first. Pick your options, then click **Launch game**.

| Option | What it does |
| --- | --- |
| Fullscreen | Plays fullscreen (recommended) |
| Upscaler | MetalFX scales the game's picture up to your display sharply |
| FXAA edge smoothing | Smooths edges; can soften fine detail |
| Frame rate | **60** or 30. The game keeps its normal speed at 60 |
| Render resolution | How many pixels the game draws: 1600×900 (Switch), 1080p, 1440p, **4K** (default) or 5K |
| Texture filtering | Sharper ground and walls at angles: Game's own, 4×, 8×, **16×** |
| Texture sharpness | Finer texture detail at a distance: Normal, **Sharper**, Sharpest |


On first launch the builder copies its tools to `~/Library/Application Support/IZZATscripts Connections Builder/`. Builds run from there, because macOS doesn't allow writing inside a signed app.

## Tips

- **60 FPS:** set **Frame rate** to 60 in the launcher. It uses the same change as the community 60 FPS patch for 1.7.0 by M0chila (<https://gbatemp.net/threads/naruto-x-boruto-ultimate-ninja-storm-connections-60-fps-mod-v1-7-0.684554/>): the game draws 60 frames a second and keeps its normal speed.
- **Sharpest picture:** **Render resolution** 4K holds 60 FPS on an M4 Max. 5K matches a 5K display and is best at 30 FPS. On a smaller Mac, try 1440p.
- **Smooth motion:** play fullscreen. A 75 Hz or 120 Hz display switches to 60 Hz while the game runs, so frames are evenly spaced.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| "No prod.keys" | Put your keys at `~/.switch/prod.keys`. |
| Metal or shader compile errors | Install the Metal Toolchain (see above) and make sure `xcode-select -p` points to Xcode.app. |
| `dotnet` not found | Install the .NET 10 SDK and open a new Terminal. |
| "The build needs Python 3.12 or newer" | Run `brew install python@3.12`, then build again. |
| The game drops below 60 FPS | Lower **Render resolution** (4K → 1440p) in the launcher. |
| The app won't open ("damaged" or "unidentified developer") | Right-click the app and choose **Open**, or run `xattr -cr "STORM Connections Builder.app"`. |
| Out of disk space | Free about 20 GB, or delete the old cache in `~/Library/Application Support/Storm Connections Builder/work`. |
