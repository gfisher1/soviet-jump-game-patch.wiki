# How It Works

The plugin (`plugin/src/`) makes the client reach the menu without the live services:

1. **Skips the dead auth flow** — Harmony-prefixes `EPB.Networking.Authentication.CheckForAuth`
   so the failing Steam→PlayFab login never runs (Steam is still brought up, which the menu needs),
   and `ForceUpdatePlayFab.AuthenticationRoutine` so the menu gate is satisfied instead of blocking.
2. **Injects a local session** — builds a synthetic `PlayFabAccount` + `TitleData`.
3. **Stubs the local player's PlayFab customization fetch** so spawning doesn't abort.
4. Forces `ClientPermission.IsDeveloper = true` and can redirect the backend URL.

**Local bot match** fixes several bugs that only surface when you "play as the server":
`PlayerObjectRegistry.ServerPlayer` (bots polluted it, so the real player never spawned),
`RoundManager.GetTargetBotPlayerCount` (returned 0 → no bots), the empty-catalog palette
crash in `PlayerMachine.Attached`, and `PlayerObject.RandomizeCustomization`'s infinite loop.

## Source files

| File | Role |
| --- | --- |
| `Plugin.cs` | BepInEx entry point, config bindings, hotkeys |
| `Patches.cs` | Harmony patches (auth bypass, backend redirect) |
| `OfflineSession.cs` | Synthetic local session |
| `LocalMatch.cs` | Local bot-match hosting + join |
| `ServerBrowser.cs` | Fetches and describes the server list |
| `Heartbeat.cs` | Advertises hosted matches to the backend |
| `SjgCommands.cs` | In-game Quantum Console commands |
