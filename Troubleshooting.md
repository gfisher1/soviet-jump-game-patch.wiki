# Troubleshooting

| Symptom | Fix |
| --- | --- |
| Nothing changes; no `BepInEx/LogOutput.log` | BepInEx isn't loading. On Linux/Proton add `WINEDLLOVERRIDES="winhttp=n,b" %command%` to Launch Options. |
| Still stuck on the auth screen | Check `OfflineMode = true` and that BepInEx loaded (see `BepInEx/LogOutput.log`). |
| No servers appear | Set `Server.ApiBaseUrl` to your backend (the installer does this; the default is `sjg.dnd.wtf`). |
| Can't join a server | Make sure its UDP port is reachable, and that the address is `host:port` (default port `42010`). |
| `F6`/`F8` do nothing | Those hotkeys may be `(empty)` in the config, or the game consumed the key — change `ConnectHotkey` / `HostHotkey`. |

## Where to look

- **Plugin log:** `<game>/BepInEx/LogOutput.log`
- **Backend log:** stdout of the [`soviet-jump-game-server`](https://git.gfi.sh/gfisher/soviet-jump-game-server)
  container/process
