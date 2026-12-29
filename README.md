# Roblox Anti-Cheat Demo

Small, defensive, server-authoritative anti-cheat toolkit for Roblox games, written in pure Luau. The core modules have no Roblox dependencies, so they run and are tested under the standalone [Luau CLI](https://github.com/luau-lang/luau/releases) as well as inside Roblox.

**Design principle:** the client is untrusted input. Client-side detection is telemetry, never enforcement. Every remote call is rate-limited and schema-validated; movement and combat are judged on the server; thresholds emit review events instead of auto-banning.

See [`SECURITY.md`](SECURITY.md) for the threat model behind these modules.

## Layout

```
roblox-anticheat-demo/
├── SECURITY.md                         threat model + mitigation checklist
├── default.project.json                Rojo mapping (ServerScriptService)
├── run_tests.luau                      pure-Luau test suite (17 tests)
├── src/server/
│   ├── AntiCheatDemo.server.luau       Roblox wiring example (remotes, Heartbeat, spawn exemption)
│   └── AntiCheat/
│       ├── Telemetry.luau              structured, severity-tiered event log
│       ├── ViolationTracker.luau       sliding-window counter, fires once per burst
│       ├── RateLimiter.luau            per-key token bucket with retry-after
│       ├── RemoteGuard.luau            rate limit -> schema -> validate -> isolated handler
│       ├── MovementValidator.luau      server-side speed / teleport checks with ping grace
│       └── CombatValidator.luau        server-owned cadence, ammo, reload, range, LOS
└── LICENSE                             MIT
```

## Modules

| Module | What it does | Key API |
|---|---|---|
| `Telemetry` | Emits structured events (`playerId`, `signal`, `severity`, `value`, `threshold`, `detail`, `timestamp`), keeps a bounded history and counters. Severities: `info`, `flag`, `throttle`, `restrict`, `review`. | `Telemetry.new{ sink, clock, maxHistory }`, `emit(event)`, `history(filter?)`, `count(severity?)`, `clear()` |
| `ViolationTracker` | Sliding-window violation counter per key. Returns `(countInWindow, exceededLimit)`; clears the key when the limit is crossed so escalation fires once per burst. | `ViolationTracker.new{ windowSeconds, limit }`, `add(key, now)`, `count(key, now)`, `reset(key)`, `clear()` |
| `RateLimiter` | Token bucket per key. Starts full at `burst`, refills at `rate` tokens/second, returns `(allowed, retryAfterSeconds)`. Supports per-key overrides. | `RateLimiter.new({ rate, burst }, clock?)`, `consume(key, cost?)`, `tokens(key)`, `setLimit(key, config?)`, `remove(key)`, `clear()` |
| `RemoteGuard` | One wrapper for `RemoteEvent` handling. Order: rate limit (throws away malformed spam cheaply) -> positional schema (`type`, `integer`, `min`, `max`, `minLength`, `maxLength`, `pattern`) -> optional semantic `validate` -> handler isolated with `xpcall`. Rejections feed `ViolationTracker`; `onThreshold` fires once per burst. | `RemoteGuard.new{ telemetry, clock, defaultRate, violationWindow, violationLimit, onThreshold }`, `define(name, { schema, validate?, handler, rate?, cost? })`, `dispatch(name, player, ...)` -> `(ok, reason)`, `removePlayer(playerId)` |
| `MovementValidator` | Compares consecutive server position samples. Two signals: `speed` (moved further than `allowedSpeed * (dt + pingGrace + jitter)`) and `teleport` (raw speed over `teleportSpeed`). Ping is clamped to `maxPingMs` so a client cannot spoof a huge ping for infinite grace. `allowServerMovement` exempts respawns/dashes/knockback while keeping the baseline updated; `setAllowedSpeed` handles speed boosts/vehicles. | `MovementValidator.new{ telemetry, baseSpeed, pingGraceFactor, jitterSeconds, maxPingMs, teleportSpeed, minSampleSeconds, violationWindow, violationLimit, onThreshold }`, `check(playerId, {x,y,z}, now, pingMs)` -> `(allowed, reason, evidence)`, `allowServerMovement(playerId, now, duration)`, `setAllowedSpeed(playerId, speed?)`, `remove(playerId)`, `clear()` |
| `CombatValidator` | Server owns weapon stats and per-player state. `fire` checks equipped weapon, reload state, ammo, fire interval, then target validity, range + tolerance and optional server `raycast` LOS. Ammo/cadence are consumed by any on-time shot (even if the target check fails), so rejecting a target does not grant a free shot. Returns server damage when accepted. | `CombatValidator.new{ telemetry, weapons, raycast?, isValidTarget?, hitTolerance, violationWindow, violationLimit, onThreshold }`, `equip(playerId, weapon, now)`, `reload(playerId, now)`, `fire(playerId, { now, origin, targetId?, hitPosition? })` -> `(accepted, reason, damage?)`, `ammo(playerId, weapon?)`, `removePlayer(playerId)` |

Weapon spec: `{ fireInterval, magazine, reloadTime, damage, maxRange }` (all numbers `> 0`).

### Reasons returned by `RemoteGuard:dispatch`

- `"ok"` — accepted and handler ran
- `"rate_limit"` — token bucket empty (`severity = "throttle"`, includes `retryAfter`)
- `"invalid_args"` — schema failure (`severity = "flag"`)
- `"invalid_request"` — `validate` returned false
- `"handler_error"` — handler threw; logged, caller still gets `(false, "handler_error")`

### Reasons returned by `MovementValidator:check`

- `"ok"` — within tolerance
- `"exempt"` — inside a server-movement exemption window
- `"ignored"` — duplicate/non-increasing timestamp or interval below `minSampleSeconds`; baseline kept so the next sample covers the full interval
- `"speed"` — moved farther than `allowedSpeed * effectiveDt`
- `"teleport"` — raw speed over `teleportSpeed`

### Reasons returned by `CombatValidator:fire`

- `"ok"`, `"no_weapon"`, `"reloading"`, `"empty"` (not counted as suspicious), `"fire_rate"`, `"invalid_target"`, `"range"`, `"blocked_los"` (counted toward `ViolationTracker`).

## Quick start

### Run the tests (no Roblox needed)

Grab the Luau CLI binaries from [luau-lang/luau releases](https://github.com/luau-lang/luau/releases) and, from this directory:

```sh
luau run_tests.luau
```

Expected:

```
PASS  telemetry stores, filters, counts and trims events
... (17 total) ...
17 passed, 0 failed
```

### Inside Roblox

With [Rojo](https://rojo.space/): `rojo serve default.project.json` and sync into a place. Without Rojo: put the `AntiCheat` folder and `AntiCheatDemo.server.luau` (renamed `AntiCheatDemo`, class `Script`) directly in `ServerScriptService`.

The demo script creates two `RemoteEvent`s under `ReplicatedStorage/AntiCheatDemo` (`BuyItem`, `ReportShot`), wires them through `RemoteGuard`, samples movement on `Heartbeat`, and prints structured flags. It does not kick or ban anyone.

### Minimal server example

```lua
local Telemetry = require(script.Parent.AntiCheat.Telemetry)
local RemoteGuard = require(script.Parent.AntiCheat.RemoteGuard)

local telemetry = Telemetry.new()
local guard = RemoteGuard.new({
    telemetry = telemetry,
    defaultRate = { rate = 10, burst = 20 },
    violationWindow = 10,
    violationLimit = 12,
    onThreshold = function(playerId, summary)
        warn("review player", playerId, summary.source, summary.reason, summary.count)
    end,
})

guard:define("BuyItem", {
    schema = {
        { type = "string", minLength = 1, maxLength = 32, pattern = "^[%w_]+$" },
        { type = "number", integer = true, min = 1, max = 10 },
    },
    validate = function(_player, itemId, quantity)
        return quantity <= 10 and itemId ~= "admin_sword", "not purchasable"
    end,
    handler = function(player, itemId, quantity)
        -- Deduct currency and grant the item here, using server-owned data.
    end,
})

local buyRemote = ReplicatedStorage.AntiCheatDemo.BuyItem
buyRemote.OnServerEvent:Connect(function(player, ...)
    guard:dispatch("BuyItem", player, ...)
end)
```

### Movement check

```lua
local movement = MovementValidator.new({
    telemetry = telemetry,
    baseSpeed = 16,
    pingGraceFactor = 1.0,
    maxPingMs = 300,
    jitterSeconds = 0.06,
    teleportSpeed = 250,
    violationWindow = 3,
    violationLimit = 5,
})

-- Call when your own server code teleports/dashes/knocks the player:
movement:allowServerMovement(player.UserId, os.clock(), 1.0)

-- Call for every server position sample:
local allowed, reason, evidence = movement:check(player.UserId, { x = pos.X, y = pos.Y, z = pos.Z }, os.clock(), player:GetNetworkPing() * 1000)
```

### Combat check

```lua
local combat = CombatValidator.new({
    telemetry = telemetry,
    weapons = {
        pistol = { fireInterval = 0.22, magazine = 12, reloadTime = 1.4, damage = 24, maxRange = 150 },
    },
    hitTolerance = 4,
    raycast = function(attackerId, targetId, origin, hitPosition)
        -- Return true when line of sight from origin to hitPosition is clear.
        return true
    end,
    isValidTarget = function(attackerId, targetId)
        return attackerId ~= targetId
    end,
})

combat:equip(player.UserId, "pistol", os.clock())
local accepted, reason, damage = combat:fire(player.UserId, {
    now = os.clock(),
    origin = serverObservedOrigin,          -- never trust a client origin
    targetId = targetUserId,
    hitPosition = { x = hitX, y = hitY, z = hitZ },
})
if accepted then
    -- apply `damage` on the server
end
```

## Tuning notes

- **Ping grace:** `effectiveDt = dt + min(pingMs, maxPingMs) / 1000 * pingGraceFactor + jitterSeconds`. Raising `maxPingMs` or `pingGraceFactor` lowers false positives on laggy mobile players; raising `teleportSpeed` only changes the hard cap.
- **False positives are a real cost.** Lag spikes, controller input, dashes, knockback, vehicles and respawns all look like speed/teleport if you only look at one sample. That is why exemptions exist, why violations must accumulate inside a window, and why thresholds only fire `review` events.
- **Progressive enforcement:** `onThreshold` is intentionally a hook. The demo only warns. If you add kicks or restrictions, do it there, once per burst, and keep the evidence (telemetry history + your own logs) for review.
- **Never trust client-supplied origins, cooldowns, ammo or damage.** `ReportShot` takes only target + hit position from the client; the origin comes from the server's view of the shooter, and firing state lives in `CombatValidator`.
- **Client-side anti-cheat is optional telemetry.** It can feed risk scores, but every enforcement decision must be reproducible from server state.

## Verification

- `luau run_tests.luau` -> `17 passed, 0 failed` (Telemetry, ViolationTracker, RateLimiter, RemoteGuard, MovementValidator, CombatValidator).
- `luau-compile --null` parses all 8 Luau files (modules, demo script, test suite).
- `luau-analyze` reports no type errors. The three dual-environment modules (`RemoteGuard`, `MovementValidator`, `CombatValidator`) reference the Roblox-injected `script` global in their require line, so standalone `luau-analyze` flags only those `Unknown global 'script'` lines; they are expected outside Roblox.

## Limitations

- ESP/wallhack and aimbots cannot be reliably stopped server-side; reduce their value by replicating less and validating every action.
- `CombatValidator` validates hitscan claims against a hit position; it does not do lag-compensated rewind or animated-hitbox verification. Add those server-side if your game needs them.
- No DataStore/profile locking, no ban persistence, no dashboard. Those are game-specific.
- Aim/trigger-bot detection is not included: it is probabilistic and easy to get wrong in both directions.

## License

MIT — see [`LICENSE`](LICENSE).
