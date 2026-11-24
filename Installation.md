# Installation

## Requirements

- The retail game (bring your own, legally obtained copy).
- **Nothing else.** The [release download](https://github.com/gfisher1/soviet-jump-game-patch/releases)
  bundles everything — BepInEx *and* the built plugin — so there is nothing to install and
  no internet connection is needed.

## Install (recommended)

Download the latest `sjg-patch-*.zip` from the
[releases page](https://github.com/gfisher1/soviet-jump-game-patch/releases) and unzip it
anywhere. It contains the loader, the plugin and the installers.

**Windows:** double-click **`Install.bat`**. It finds the game automatically (drag the game
folder onto the file, or paste the path, if it can't) and copies BepInEx + `SjgPatch.dll`
into it. Then launch the game through Steam.

**Linux / Steam Proton:** from a terminal in the unzipped folder:

```bash
./install.sh
```

then set the game's **Launch Options** in Steam to:

```
WINEDLLOVERRIDES="winhttp=n,b" %command%
```

Both installers ask which backend to use:

```
Default server address [sjg.dnd.wtf]:
```

Press **Enter** to accept the default (`sjg.dnd.wtf`), or type your own. The answer is
written to `BepInEx/config/games.gfi.sjg.patch.cfg` as `[Server] ApiBaseUrl`. If that config
file already exists it is left untouched, so your settings are never clobbered.

**Already have BepInEx?** Skip the installers and just drop `SjgPatch.dll` into
`<game>/BepInEx/plugins/`.

## Install (from the git checkout)

The scripts work straight from a clone too. In that case BepInEx is downloaded once (needs
`curl`/`wget` + `unzip`) and the plugin is taken from `dist/` — or built with Mono if it is
missing:

```bash
./install/install.sh "/path/to/Soviet Jump Game"       # Linux
.\install\install.bat  "C:\path\to\Soviet Jump Game"   # Windows (thin wrapper over install.ps1)
```

## Uninstall

**Release bundle:** run `Uninstall.bat` (Windows) or `./uninstall.sh "/path/to/game"` (Linux).

**Checkout:**

```bash
./install/uninstall.sh "/path/to/game" --with-bepinex          # Linux
.\install\install.ps1  "C:\path\to\game" -Remove -WithBepInEx  # Windows
```

Add `-WithBepInEx` / `--with-bepinex` to remove the loader as well.
