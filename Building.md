# Building

The prebuilt `dist/SjgPatch.dll` works on Windows and Linux, so you only need this if you
change the code. The plugin is plain C# compiled with Mono's `mcs`.

```bash
# Linux / macOS
./plugin/build.sh "/path/to/Soviet Jump Game"     # -> dist/SjgPatch.dll
```

```powershell
# Windows (requires Mono on PATH)
powershell -ExecutionPolicy Bypass -File .\plugin\build.ps1 -GameDir "C:\path\to\Soviet Jump Game"
```

`build.sh` needs the game's managed assemblies
(`<game>/SovietJumpGame_Data/Managed`) and `BepInEx` itself
(`<game>/BepInEx/core/BepInEx.dll`) to resolve its references:

```bash
podman run --rm --userns=keep-id --security-opt label=disable \
  -v /path/to/game:/game:ro -v "$PWD":/src -w /src mono:latest \
  bash -lc './plugin/build.sh /game /src/dist'
```

## Layout

```
plugin/src/       C# plugin sources
plugin/build.sh   builds dist/SjgPatch.dll with mcs (Linux/macOS)
plugin/build.ps1  builds it on Windows (Mono required)
install/          install / uninstall / fetch-bepinex  (.sh and .ps1/.bat)
packaging/        builds the offline release bundle (assemble.sh + README.txt)
scripts/          release helper used by CI
.gitea/workflows  CI: builds the bundle and publishes the release on v* tags
dist/             prebuilt SjgPatch.dll (+ generated release bundle)
docs/             screenshots
```
