# Roblox Client–Server Security & Anti-Cheat — Threat Model and Mitigations

This is the threat model behind the modules in this repository. The short version: the server is the only trusted authority, remotes are hostile input, and client-side detection is telemetry rather than enforcement.

## 1. Trust model

- The Roblox client runs on hardware the player controls. An exploiter can read and modify memory, hook Luau functions on the client, call `fireEvent`/`invokeServer` with arbitrary values, spoof instance properties, and destroy or clone local instances.
- **The server is the only trusted authority.** Every remote event is attacker input. Every client-set property (`WalkSpeed`, `JumpPower`, `CFrame`, health, ammo, cooldowns) is untrusted unless the server produced it.
- **Client-side anti-cheat is telemetry, not enforcement.** Any check that runs on the client can be disabled by the exploiter. It can raise the cost of cheating and feed reports, but the server must remain correct even if every client lies.
- **Obfuscation is not security.** Client code and any string or constant in it can be dumped. Secrets (API keys, webhook URLs, admin tokens, DataStore logic) never belong in `ReplicatedStorage`, `StarterPlayerScripts`, tools, or any replicated instance.

## 2. Threat catalog

| Attack | Client vector | Server-side mitigation | In this repo |
|---|---|---|---|
| Speed / teleport / fly | Character `CFrame`, `Humanoid.WalkSpeed`, velocity injection | Server records authoritative position on a fixed tick; reject displacement over `allowedSpeed * dt`; server sets speed/jump values; flag stacked violations over a rolling window; allow explicit game mechanics (dash, knockback, vehicles) via server-issued movement exemptions. | `MovementValidator`: `speed` / `teleport` signals, `allowServerMovement`, `setAllowedSpeed`, clamped ping grace, burst threshold. Demo samples on `Heartbeat`. |
| Remote spam / flood | Firing RemoteEvents hundreds of times per second, malformed payloads | Per-player token-bucket rate limit on the server; strict argument count, type, range and semantic checks; drop and count invalid calls; escalate only after sustained abuse. Avoid RemoteFunctions for untrusted calls (yield abuse). | `RemoteGuard` + `RateLimiter`: rate limit runs before validation; schema + optional `validate`; handler isolated with `xpcall`; `"throttle"` vs `"flag"` severities. |
| Logic abuse on remotes | Passing another player's name, negative or huge amounts, forged IDs or roles | Derive identity from the server-side `Player` argument, never from client-supplied userId/role; clamp numeric inputs; validate state transitions; treat every field as hostile. | `RemoteGuard` schema (`integer`, `min`, `max`, `minLength`, `maxLength`, `pattern`) + per-remote `validate`; `ReportShot` never accepts an origin from the client. |
| Client property tampering | Editing Humanoid fields, team flags, friendly-fire flags, local attributes | Keep authoritative copies in server-only tables; re-assert critical values server-side; never branch security logic on client attributes. | `CombatValidator` owns weapon stats, ammo, reload and cooldowns server-side; `MovementValidator` owns allowed speed. |
| Physics exploits | Impulse, fling, velocity spam, seat/platform-stand abuse | Server validates velocity and position changes; treat sudden velocity spikes as flags; control network ownership where it matters; handle seat exit/teleport state transitions server-side. | `MovementValidator` `teleport` signal + `allowServerMovement` for intentional transitions. |
| Combat cheats (aimbot, hit spoofing, rapid fire) | Hooks on client weapons, forged hit events, modified fire delays | Server owns fire rate, ammo, cooldown and damage; validate hit origin, distance, line of sight and target validity server-side; prefer server-side hit confirmation. Aim and trigger-bot detection is inherently limited — risk scoring, not proof. | `CombatValidator`: `fire_rate`, `empty`, `reloading`, `invalid_target`, `range`, `blocked_los`; server damage returned on accept; demo supplies `isValidTarget` and `raycast` hooks. |
| ESP / wallhack | Reading replicated instances and positions | Do not replicate hidden data; stream visibility server-side; minimize what clients receive. This cannot be fully prevented, only reduced. | Out of scope for the modules (architecture rule, see §5). |
| Tool / weapon abuse | Equip loops, dropping, ammo/damage tampering | Server applies damage and consumes ammo; cap equip frequency; validate tool state. | `CombatValidator` weapon state is server-owned and per-weapon. |
| Economy duping / trade fraud | Replaying remotes, forged receipts, race conditions | All inventory/currency authority server-side; idempotent transactions with unique IDs and ledger records; validate both sides of a trade atomically; test trade/stock dupe patterns. | Pattern shown by `BuyItem` in the demo (schema + semantic validation before any grant); full ledger is game-specific. |
| Save data manipulation | Sending save payloads, triggering load/save remotes | Profiles stored and locked server-side; never accept saved state from the client; session-lock and version data. | Out of scope; see §5. |
| Ban / kick bypass | New accounts, client-side evidence spoofing | Do not auto-permanent-ban on one client signal; keep server-side evidence snapshots and a review path; confirm evidence from server state. | `ViolationTracker` + `Telemetry` + `onThreshold`: one review event per burst, evidence in the event log. |
| Secret leakage / webhook abuse | Dumping client strings, spamming webhooks | Server-only secrets; proxy external calls through authenticated, rate-limited server endpoints; never ship webhooks or tokens to the client. | Architecture rule; `RemoteGuard` supports audit/rate limits for server endpoints. |
| Remote instance injection / loop breaking | Destroying local instances, changing parents, `nil` injections | Never depend on client instances for loops or enforcement; server owns all game loops and state. | All modules run in `ServerScriptService`; no client-side state is authoritative. |

## 3. Detection, response, and false positives

- **Telemetry first:** structured events — `playerId`, `signal`, `severity`, `value`, `threshold`, `detail`, `timestamp` (`Telemetry`). Severity tiers: `info` -> `flag` -> `throttle` -> `restrict` -> `review`.
- **Signals implemented:** rolling movement distance vs speed allowance, raw teleport speed, per-remote calls seen through the token bucket, invalid payloads, suspicious combat rejects.
- **False positives are a real cost.** Lag spikes, controller input, high ping, knockback, dashes, vehicles, and spawning/animation displacement can look like speed or teleport. Tie tolerance to ping (with a hard clamp), require sustained violations over a window, and put intentional mechanics behind server-issued exemptions (`allowServerMovement`, `setAllowedSpeed`).
- **Progressive enforcement:** flag -> throttle -> (caller-defined) kick or temporary restriction -> manual review. `onThreshold` fires once per burst, never once per violation. Evidence should be kept server-side per action. Never permanent-ban from a single heuristic.
- **Test the detector with synthetic exploit patterns** (speed step, teleport jump, remote flood, malformed args, rapid fire, out-of-range hits) and with jitter/lag cases to confirm mechanics and laggy players do not trip flags. The test suite covers both directions.

## 4. Architecture checklist

- [x] Server-authoritative movement validation with configurable tolerance, ping grace and exemptions (`MovementValidator`).
- [x] Remote wrapper enforcing argument count, types, bounds/pattern, semantic validation and per-player rate limits (`RemoteGuard`, `RateLimiter`).
- [x] Server-side combat validation: fire rate, ammo, reload, target validity, range, optional line-of-sight (`CombatValidator`).
- [ ] Economy/inventory transactions atomic, idempotent and ledgered server-side (game-specific; `BuyItem` shows the validation pattern only).
- [ ] Secrets verified absent from replicated assets (audit your place; this repo ships none).
- [x] Minimal remote surface — the demo replicates two `RemoteEvent`s and nothing else.
- [x] Structured anti-cheat logging separated from gameplay logs, with severity tiers (`Telemetry`).
- [ ] DataStore/profile session locking and versioned schemas (game-specific; use a proven library such as ProfileStore/ProfileService).

## 5. Known limitations

- ESP, wallhack and aimbots cannot be stopped reliably from the server; reduce their value through data minimization and server-side validation.
- Client-side detection is bypassable and should never be the sole basis for a ban.
- Movement and hit validation always trade strictness against lag fairness; tune with measured ping distributions rather than guesses.
- `CombatValidator` validates hitscan claims against a reported hit position; it does not implement lag compensation or animated hitbox rewind.
- Thresholds only emit `review` events in this repository. Any kick, mute or restriction is a policy decision left to the game.
