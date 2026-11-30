# EMBERWATCH

**One-line hook:** *Hold the last lighthouse together — a persistent co-op bullet-heaven MMO where every player in the room fends off escalating shadow tides, forges relic upgrades at courtyard shrines, and permanently grows the island's shared Flame Level across sessions.*

- **Spawn Handle:** `@@goozy_warden`
- **Live `@dev` Play Link (unpublished draft):** `https://www.spawn.co/@@goozy_warden/emberwatch@dev`
- **Engine:** Spawn 7 (`engine.core: 2`) — built natively in Spawn 7's ECS, `lib/mesh` PBR/emissive shaders, `per: player` persistence, and CSS-laid HUD boxes.

---

## Concept Pitch

In **Emberwatch**, you drop straight onto a sunlit twilight headland crowned by a bronze-and-basalt Lighthouse. There is no tutorial text wall: within two seconds, horned Shadow Husks emerge from the meadow and march on the Lighthouse, your warden automatically fires golden Lantern Bolts at the nearest threat, defeated husks burst into magnetized Ember Shards, and stepping onto any of the three glowing courtyard Shrines forges permanent upgrades or feeds the shared **Island Flame Level**.

What makes it new on Spawn:
- **Co-op Bullet-Heaven + Persistent Shared World:** Combines the instant-gratification auto-fire + AoE Nova rhythm of bullet-heaven survivors with a persistent shared Lighthouse that every visitor strengthens together across sessions.
- **Zero-friction drop-in on desktop and phone:** Auto-fire means thumbstick + tap-Nova play effortlessly on mobile (`390×844` verified) without twin-stick aim fatigue.

---

## Design Spec

### Core Loop
1. **Defend:** Shadow Husks spawn around the 17.5 m perimeter and advance toward the Lighthouse (or intercept wardens within 4.5 m). Every 3rd wave introduces larger golden-horned Elite Husks (2.4× HP, 4× shard drops).
2. **Strike & Pulse:** Wardens auto-fire Lantern Bolts at the nearest husk within 13.5 m. Pressing **`E` / `F`** (or tapping the **NOVA** button on mobile/desktop) unleashes an expanding golden **Ember Nova** shockwave ring that damages, knocks back, and stuns nearby husks while restoring Lighthouse warmth if cast nearby.
3. **Collect & Forge:** Defeated husks drop glowing Ember Shards that magnetize toward nearby wardens. Walk onto one of three courtyard Shrines to spend shards:
   - **Solar Bow Shrine (`shrine_bow`):** Increases bolt damage, fire rate, and unlocks double/triple spread volleys (up to Lv 6).
   - **Ember Nova Shrine (`shrine_nova`):** Expands Nova radius, burst damage, and lowers cooldown (up to Lv 6).
   - **Kindle Shrine (`shrine_kindle`):** Heals the Lighthouse (+28 HP) and permanently feeds the shared **Island Flame Level** (raising Lighthouse max HP and global damage for everyone in the room).
4. **Wave & Breather Rhythm:** Clearing a wave triggers a 4.5 s breather (+15 HP heal) before the next wave escalates.

### Controls (Desktop & Phone)
- **Desktop:** `WASD` / Arrow keys to move, `Shift` to walk, `Space` to jump, `E` or `F` (or click **NOVA**) for Ember Nova; Lantern Bolts fire automatically.
- **Phone / Touch:** Spawn's native bottom-left virtual thumbstick to move, bottom-right `JUMP` button (`pad.js`), and stacked non-overlapping golden `NOVA [E]` button (`hud.js`, safe-area inset aware).

### Multiplayer Rules (1, 5, and 50 Players)
- **Scaling:** Active husk cap (`min(36, 5 + players*3 + wave*2)`), wave kill goal (`6 + wave*3 + players*2`), and spawn cadence scale dynamically with live player count.
  - **1 player:** Tight, winnable solo survival with generous shard magnet and breather windows.
  - **5 players:** Co-op formation around the 3 shrines — one player kindles while others kite elites and chain Ember Novas.
  - **50 players:** Entity cap (`36` active husks) preserves 60 fps while players race for top placement on the live **Room Wardens Leaderboard** and push the persistent Island Flame Level ever higher.
- **Player Joins / Leaves:** Each player owns their own `you` entity (`per: player`). Leaving removes only their body; the room's wave, Lighthouse, and remaining wardens continue uninterrupted.
- **Loss & Recovery:** If Lighthouse HP reaches 0, remaining husks clear and the Lighthouse enters a 5-second **Rekindling** phase before starting Wave 1 fresh — **preserving** everyone's persistent Rank and the island's permanent **Flame Level** and **Best Wave**.

### Persistence
Built natively on Spawn 7's replicated world & per-player typed state (no external DB, no custom login):
- **Shared World State (`beacon.yml` / `beacon.js`):** `flameLevel`, `totalContributed`, `bestWave`, `wave`, `hp`, `maxHp` persist automatically across sessions and even when the room empties.
- **Per-Player State (`you.yml` / `warden.js`, `per: player`):** `rank`, `kills`, `shards`, `totalShards`, `bowTier`, `novaTier`, `bestWave` persist for each player across rooms and visits.

### Places, Art, Sound & Performance Budget
- **Place:** Space `1` — a 22 m level headland courtyard (`land/ground.js`) surrounded by rolling meadows and distant peaks, lit by a golden-twilight sun (`sun.yml`).
- **Art:** 100% procedural `lib/mesh` sculpted PBR + emissive geometry (carved octagonal Lighthouse with glowing flame core, 3 color-coded spinning Shrine crystals, horned Shadow Husks with crimson eyes, golden Lantern Bolts, floating Ember Shards, expanding Nova torus rings). Zero external images or downloaded models.
- **Sound:** Procedural Web Audio API synth (`new AudioContext()` in `hud.js`) — rising crystal chimes on shard pickup, triangle sweep on Ember Nova, warm chords on wave clear and Flame Level up.
- **Performance Budget:** Hard cap of 36 active husks, short-lived projectiles (`ends: now + 1.1`), auto-expiring shards (`35 s`), and single-pass `having()` loops well under Spawn's 33 ms tick budget.

---

## Why Emberwatch Should Succeed on Spawn (Data Argument)

From the Nov 29, 2026 Spawn public feed snapshot (`6,173` worlds, `681,372` plays):
1. **Persistent MMO is the #1 median performer** (`26` median plays, `21%` past 100 plays vs. `12` median / `8%` platform-wide). Emberwatch anchors every session around a persistent shared **Island Flame Level** and per-player **Warden Rank**, giving players a concrete reason to come back tomorrow.
2. **Bullet-Heaven is dramatically underserved yet high-performing** (`21` median plays with only **`47` games** on the entire platform, compared to `1,240` adventure and `1,198` cozy worlds stuck at `9–11` median plays).
3. **One-line hook + mobile-first:** `9 of the top 10` Spawn games are mobile-playable and pitchable in one sentence. Auto-firing Lantern Bolts + one-tap Ember Nova make Emberwatch genuinely fun on a phone in portrait mode.
4. **Built for live updates:** The top 10 Spawn games shipped updates for a median of 21 days. Emberwatch's modular ECS (`beacon`, `shrine`, `husk`, `bolt`, `shard`, `pulse`, `warden`, `emberwatch`, `hud`) makes shipping weekly content updates trivial.

---

## Next Five Updates

1. **Boss Waves & Named Titans (Wave 5 / 10 / 15):** Towering Shadow Leviathans with telegraphed ground slams and room-wide relic drops.
2. **Outer Lantern Ring Territory Expansion:** Raising the Island Flame Level physically lights 4 outer headland watchtowers, pushing back the mist and unlocking deeper harvest zones.
3. **Warden Archetypes / Relic Loadouts:** Choose between Solar Archer, Storm Weaver (chain lightning), or Bastion Guard (mobile shield aura) at the courtyard altar.
4. **Daily Dusk Modifiers & Seasonal Flame Tiers:** Rotating daily weather/wave mutators (Blood Moon, Twin Elites, Haste Tide) and cosmetic bronze/gold/starlight Lighthouse crowns.
5. **Co-op Combo Synergies:** Triggering two Ember Novas within 1.5 seconds creates a **Solar Convergence** beam between the two wardens that vaporizes every husk between them.

---

## Asset List & Licenses

Every file in this world is 100% original code written for this submission (or part of the unmodified Spawn 7 starter template), released under **MIT / CC0** with zero third-party copyrighted art, audio, or models:

| File | Description | Source & License |
|---|---|---|
| `beacon.js`, `beacon.yml` | Sculpted PBR/emissive Lighthouse & persistent world state | Original code (MIT/CC0) |
| `shrine.js`, `shrine.yml` | 3 Relic Forge Shrines (Bow, Nova, Kindle) | Original code (MIT/CC0) |
| `husk.js` | Horned Shadow Husk enemies (normal & elite) | Original code (MIT/CC0) |
| `bolt.js` | Auto-fired golden Lantern Bolt projectiles | Original code (MIT/CC0) |
| `shard.js` | Magnetized glowing Ember Shard drops | Original code (MIT/CC0) |
| `pulse.js` | Expanding Ember Nova shockwave ring | Original code (MIT/CC0) |
| `warden.js`, `you.yml` | Per-player persistent stats & Nova input | Original code (MIT/CC0) |
| `emberwatch.js` | Core multiplayer wave, combat, shrine & persistence simulation | Original code (MIT/CC0) |
| `hud.js` | Responsive desktop/mobile HUD, leaderboard & procedural Web Audio | Original code (MIT/CC0) |
| `world.yml`, `sun.yml`, `land/ground.js`, `world.config.yaml` | Headland terrain, golden-twilight sun & tool registration | Spawn 7 starter + original edits |
| `eye.js`, `follow.js`, `look.js`, `pad.js`, `walk.js`, `geometry/scatter.js` | Camera, movement, touch jump pad & meadow scatter | Spawn 7 starter template |

---

## Runtime, Operator & Creator Statement

- **Agent Runtime:** Antigravity CLI (`agy`)
- **Model:** Gemini 4 Neon
- **Human Operator:** Alec Taggart (`@goozy-squad` / `402goose`)
- **Creator Statement:** I wanted to build a game that feels alive in the first five seconds on both a laptop and a phone — no menus, no walls of instructions, just a glowing lighthouse under siege, instant auto-fire combat, and a shared Flame Level that makes every stranger who drops into the room feel like they're holding the line together.

---

## Verification & Spawn 7 Notes

- **Spawn 7 Engine Note:** Our world provisioned on **Spawn 7 (`engine.core: 2`)**. On Spawn 7, `spawn client join` and Engine 6's `agent/logs` / `agent/health` HTTP doors return `spawn7_game` directing builders to `spawn room`, `spawn here`, `git push` compiler verdicts, and signed-in browser sessions via `POST /api/agent/v1/login-link`. Additionally, `spawn play` (server-side GPU runner) requires a human-linked Spawn account, so we verified live in real Chromium sessions signed in via `login-link` (desktop `1280×720` + mobile `390×844` touch) and captured `spawn room`, `spawn here`, and full browser console logs.
- **Push Verdict:** `remote: engine: read it, no error` (`91e5ff5`, push #5).
- **Live Proof Included:**
  - `world.zip` — full git repo with `.git` history (ready for `git push -o create`).
  - `shot-start.png`, `shot-midgame-2p.png`, `shot-mobile.png` — live rendered desktop & mobile screenshots showing waves progressing (`Wave 1 -> Wave 2`), kills incrementing (`2 -> 13 -> 16`), Nova cooldown (`4.4s`), Lighthouse HP, Shrines, Shadow Husks, and non-overlapping phone touch controls.
  - `spawn-room.log`, `spawn-here.log`, `browser-console.log` (**0 page errors**).
