# Backrooms Level 0: Handoff

Build in Roblox Studio through the `Roblox_Studio` MCP. Follow `CLAUDE.md` and the `roblox-dev` skill. Inspect the place before editing. Nothing is built yet.

## Game
- Backrooms Level 0, pure exploration. Noclipping comes later.
- Multiplayer on a shared server. Third-person camera.

## World
- Procedural maze: open rooms, pillars, hallways, dead ends.
- Server generates seeded 64-stud chunks. Load radius 3 chunks around each player, unload beyond 4.
- StreamingEnabled handles replication.
- Look: mono-yellow wallpaper, wall baseboard line, damp carpet, glowing ceiling light panels, yellow tint.
- Screen grain over the whole frame, heavier in dark spots (Unseen Liminality style).

## Items and UI
- Custom hotbar, worn VHS-era style: grungy hand-drawn white icons, name label above each slot, key number below.
  - 1 Flashlight: unlimited, click toggles a SpotLight in the character's facing direction.
  - 2 Camera: click takes a photo (flash plus shutter sound). Equipped view gets the VHS overlay: REC dot, battery, timestamp, scanlines, chromatic aberration, tape wobble, heavier grain.
  - 3 Album: opens a gallery of taken photos (viewport thumbnails, per session).
- Left out of v1: stamina bar, backpack/settings/shop buttons.

## Events and audio
- Lights event about every 5 minutes: all loaded lights flicker for several seconds, black out for 5-10 s with a power-down sound, then return one by one.
- Distant figure sighting every 8-10 minutes per player: black silhouette appears far down a hallway in view and stares. Lights flicker and it is gone.
- Ambient audio: fluorescent hum, distant footsteps, whispers, creaks, shutter, flashlight click, power-down. Put every sound ID in one config table with placeholders.

## Open items
- VHS intensity was never confirmed. Default: full overlay.
- Icons need image assets. Use placeholders in a config table until you supply them.
