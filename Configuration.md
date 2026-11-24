# Configuration

The config file `BepInEx/config/games.gfi.sjg.patch.cfg` is created on first run. (The
installer also writes the `[Server] ApiBaseUrl` value for you — see
[Installation](Installation).)

```ini
[General]
OfflineMode = true          ; bypass the dead auth (keep true)
ForceDeveloper = true       ; unlock the dev console

[Server]
ApiBaseUrl = sjg.dnd.wtf    ; your backend; enables the server browser
DirectConnectAddress = 192.168.1.50:42010  ; fixed server (host:port)
ConnectHotkey = F6
ServerBrowserHotkey = F9
MatchmakingAction = Host    ; Host | Connect | Vanilla

[LocalMatch]
HostLocalMatches = true
MatchMap = Soviet Jump Game Map A
BotCount = 20
HostPort = 42010
HostHotkey = F8
RegisterWithServer = true   ; advertise hosted matches to the backend
```

## Keys

| Key | Default | Meaning |
| --- | --- | --- |
| `OfflineMode` | `true` | Short-circuit the dead auth and run a local session. |
| `ForceDeveloper` | `true` | Force `ClientPermission.IsDeveloper = true`. |
| `ApiBaseUrl` | `sjg.dnd.wtf` | Base URL of a self-hosted server. A bare host is assumed to be **HTTPS** (`sjg.dnd.wtf` → `https://sjg.dnd.wtf/`); include a scheme for a local server, e.g. `http://127.0.0.1:8080/`. Enables the server browser + matchmaking. |
| `DirectConnectAddress` | *(empty)* | Fixed server to join, as `host:port`. |
| `ConnectHotkey` | `F6` | Join `DirectConnectAddress` (empty to disable). |
| `ServerBrowserHotkey` | `F9` | Log the server list to the log file (empty to disable). |
| `MatchmakingAction` | `Host` | What `MATCHMAKING` does: `Host` (local bot match), `Connect` (join `DirectConnectAddress`), `Vanilla`. |
| `HostLocalMatches` | `true` | `MATCHMAKING` hosts a local bot match instead of the dead services. |
| `MatchMap` | `Soviet Jump Game Map A` | Map to host locally (Map A / Map B / Map Moon / Tutorial). |
| `BotCount` | `20` | Bots spawned by a locally-hosted match. |
| `HostPort` | `42010` | UDP port a locally-hosted match listens on. |
| `HostHotkey` | `F8` | Host a local bot match from anywhere (empty to disable). |
| `RegisterWithServer` | `true` | Advertise a hosted match to the backend so it appears in server browsers. |

## Controls

| Input | Action |
| --- | --- |
| `PRACTICE` | Play the tutorial offline (always works) |
| `MATCHMAKING` / **F8** | Host a local match on a real map with bots |
| **F6** | Join the server in `Server.DirectConnectAddress` |

The game's own **Rooms** / private-match (room code) and **server/region selection** menu
entries do **not** work — they still call the shut-down live services.
