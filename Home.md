# Soviet Jump Game — Patch

A client-side patch that revives **Soviet Jump Game** (Steam AppID `1072710`, by
Fantastic Passion / Game Grumps) after its live services were shut down.

The game logs in through a chain that is now dead:

```
Steam  ──►  PlayFab (LoginWithSteam)  ──►  api.fantasticpassion.games/authenticate
```

PlayFab now answers `This request is not allowed due to API usage limits for the
title.`, the custom backend domain no longer exists, and the client sits forever on the
"authentication" screen.

This patch (a **BepInEx 5 / Harmony** plugin) short-circuits that dead gate so the game
reaches the main menu, can play offline (**Practice**), can host a **local match with
bots**, and can **join servers** from the companion backend
([soviet-jump-game-server](https://github.com/gfisher1/soviet-jump-game-server)).

Works on **Windows** and **Linux (Steam Proton)**.

## Status

- ✅ Past the dead authentication screen → main menu
- ✅ **Playable offline**: `PRACTICE` starts the game's own local Bolt server
- ✅ **Click-to-play online**: `MATCHMAKING` connects to the default server automatically —
  no setup, no hotkeys. If it can't reach one it falls back to a local match, so you're never
  stuck.
- ✅ **Solo bot match**: `MATCHMAKING` (or `F8`) hosts a local server on a real map with bots
- ✅ **Never waiting**: empty lobbies are backfilled with bots, and bots give their slots up as
  real players join
- ✅ **Server browser** + **config-file direct connect**
- ❌ The game's own **Rooms** (private match / room code) and **server/region selection**
  menu entries do **not** work — they still call the shut-down live services. Use
  `PRACTICE`, `MATCHMAKING` (`F8`) or `F6` instead.
- ⚠️ Verified in a headless Wine test environment; your real GPU/Proton session may vary

![Main menu](https://github.com/gfisher1/soviet-jump-game-patch/raw/main/docs/screenshot-menu.png)

## Documentation

| Page | What's in it |
| --- | --- |
| [Installation](Installation) | Requirements, one-click install, uninstall |
| [Configuration](Configuration) | Every config key and control, with defaults |
| [How It Works](How-It-Works) | What the plugin patches, and why |
| [Building](Building) | Compile `SjgPatch.dll` yourself |
| [Troubleshooting](Troubleshooting) | Common problems and fixes |

## Legal / disclaimer

Reverse-engineered for interoperability and preservation, with the developer's
permission, using a legally purchased copy. No copyrighted game assets are included —
you must own the game.

## License

MIT — see [LICENSE](https://github.com/gfisher1/soviet-jump-game-patch/blob/main/LICENSE).
