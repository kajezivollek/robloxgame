---
name: roblox-dev
description: Build Roblox games in Studio through the Roblox_Studio MCP. Use for any Roblox/Luau work - scripts, UI, VFX, enemies, RNG/roll systems, data saving, or game balancing.
---

# Roblox Dev

## Workflow
1. Inspect the place first (explorer tree, existing scripts) with the Roblox_Studio MCP before changing anything.
2. Extend what exists. Match its naming, folders and style so new parts blend in.
3. Build in small steps, then playtest and read the Output for errors after each step.

## Script placement
- `ServerScriptService`: server logic (combat, spawning, rolls, DataStores).
- `ReplicatedStorage`: shared ModuleScripts (configs, aura/rarity tables) and RemoteEvents in a `Remotes` folder.
- `StarterPlayer/StarterPlayerScripts`: client logic (UI, camera shake, local VFX).
- `StarterGui`: ScreenGuis (set `ResetOnSpawn = false` for persistent HUDs).
- `ServerStorage`: templates the client must not see (enemy models, loot tables).

## Security
- Server decides everything that matters: RNG results, damage, currency, inventory. The client only asks.
- Validate every RemoteEvent argument (type, ownership, range) and rate-limit with a per-player cooldown.
- Never trust positions or values sent from the client.

## Luau style
- `--!strict` where practical; type tables that cross module boundaries.
- `task.wait/spawn/delay`, never `wait/spawn/delay`.
- Use `:GetService()`, `WaitForChild` on the client, `FindFirstChild` checks on the server.
- Disconnect connections and destroy instances you create; use `Debris:AddItem` for temporary VFX.
- Keep config (stats, chances, colors) in data tables, not scattered `if` chains.

## VFX
- Server sets persistent effects (aura emitters on the character); one-shot effects (hits, rings, damage numbers) are fired to clients via a RemoteEvent and built locally.
- Use ParticleEmitter (`LightEmission = 1` for glow), Beam, Trail, PointLight, Highlight, Neon parts tweened with TweenService.
- Scale effect intensity with rarity: more emitters, light, trails, screen shake and flash for rarer results.

## RNG / roll games
- Roll rarest-first: for each item from rarest to most common, succeed if `rng:NextNumber() < luck / oneIn`; fall back to the most common.
- Show "1 in N" chances; add luck multipliers, pity/lucky rolls, auto-roll and a collection index.
- Roll animation: cycle names with easing slow-down, suspense for rare+, big reveal with flash, shake and rarity color.

## Data
- DataStore saves wrapped in `pcall`, saved on `PlayerRemoving` and `game:BindToClose`.
- Enable "Studio Access to API Services" to test saving in Studio.
