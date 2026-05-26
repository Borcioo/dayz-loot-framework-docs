# DayZ Loot Framework — Overview & How It Works

A drop-in alternative loot economy for **DayZ Standalone** (Enfusion engine) that replaces
the parts of the vanilla Central Economy (CE) responsible for *where* and *how much* loot
spawns. It keeps vanilla's item definitions and map data as input, but takes over the
distribution logic with a deterministic engine, a layered JSON config, full runtime
telemetry, and a live web map.

> This document explains **what** the framework is, **why** it exists, and **how** it works,
> end to end. It is meant to be readable without prior knowledge of the codebase.

---

## 1. The problem it solves

Vanilla CE works, but server admins hit four recurring pain points:

1. **Uneven distribution.** CE clusters roughly 80% of loot into cities. Villages and remote
   areas stay empty, so players funnel to the same few hotspots.
2. **No runtime telemetry.** Admins cannot see what actually spawned, where, or when.
3. **No hot-config.** Tuning the economy means editing XML and restarting the server.
4. **No fine-grained control.** Rules are rigid; there is no per-zone balancing or conditional
   behavior.

The framework addresses all four while **reusing vanilla input** so it stays compatible:

| Vanilla input | Reused as |
|---|---|
| `types.xml` | Base item definitions (nominal, restock, usage, tier, category) |
| `mapgrouppos.xml` + `mapgroupproto.xml` | Building positions and their loot slots |
| `areaflags.map` | Seed for the editable tier zone map |

Everything else — the distribution engine, the config layer, and the panel — is our own.

---

## 2. Architecture: three components

```
┌──────────────────┐   HTTP POST (telemetry)   ┌──────────────────────┐
│  Mod (in-game)   │ ────────────────────────▶ │   Backend (Node)     │
│  Enforce Script  │   GET (pull spawn target) │   Fastify + SQLite   │
│  server-side     │ ◀──────────────────────── │   Distribution Engine│
└──────────────────┘                           └──────────────────────┘
                                                    ▲   REST + WebSocket
                                                    │
                                              ┌──────────────────────┐
                                              │  Web panel (browser) │
                                              │  React + Leaflet      │
                                              └──────────────────────┘
```

| Component | Stack | Role |
|---|---|---|
| **Mod** | Enforce Script (`DayZLootFW/`) | Runs on the game server. Hooks CE events, executes the spawn target, streams telemetry to the backend. A "dumb executor" — it does no distribution math. |
| **Backend** | Node 22 + Fastify + better-sqlite3 (`backend/`, port 8081) | The brain. Ingests vanilla files into JSON, runs the distribution engine, stores telemetry in SQLite, serves the REST API. |
| **Web panel** | React + Vite + Leaflet + zustand (`webpanel/`, port 5173) | Admin UI. Live map with layers and filters, the config editor, the economy profile editor, and a paintable zone editor. |

**Why split this way?** The distribution algorithm is non-trivial and benefits from a real
language with unit tests (TypeScript + Vitest). Enforce Script lacks good tooling for complex
logic, so the mod stays minimal: it asks the backend "what should be where," then spawns it.
There is no native DLL — DayZ has no `callExtension`, so all mod↔backend traffic goes over
HTTP (`RestApi`).

---

## 3. How loot distribution works (the core)

This is the heart of the framework. The goal is to **invert vanilla's clustering**: instead of
weighting every individual loot slot equally (which favors dense cities), we distribute loot
**evenly across regions**, then place it within each region.

### 3.1 The pipeline, per item type

For each managed item type (e.g. `AKM`):

1. **Find eligible buildings.** A building is eligible if its loot usage, category, and tier
   all match the item. (Military rifles only spawn in military buildings in tier-4 zones, etc.)
2. **Split the item's `nominal` count across regions.** The map is divided into 500m × 500m
   regions. Each region gets a share of the total based on a **sub-linear weight**:

   ```
   region_weight = (building_count_in_region) ^ exponent
   ```

   With `exponent = 1.0` this is linear (proportional to building count — cities dominate, like
   vanilla). With `exponent < 1.0` the curve flattens: a city with 100 buildings gets
   `100^0.4 ≈ 6.3×` the weight of a 1-building hamlet instead of `100×`. Lower exponent ⇒ more
   even spread toward rural areas.
3. **Place within the region.** A multi-pass, round-robin pass picks slots inside the chosen
   buildings, enforcing a **minimum distance** between spawns of the same type so loot doesn't
   pile up. The first pass spaces widely; later passes relax the distance to fill in.
4. **Resolve world positions.** Each chosen slot's relative coordinates are rotated by the
   building's yaw and offset by its position to get the final `[x, y, z]`.

The result is a `TargetGroup` per (type, region): a `count`, a `restock` time, and a **pool of
candidate positions** (more candidates than `count`). The engine is fully **deterministic** —
seeded with a fixed PRNG, so the same seed always yields the same target.

### 3.2 Migrating loot (anti-farm)

Because each group carries a *pool* of candidates (default `3 × count`), the mod can rotate
which positions are used over time. When a player takes an item, that spot goes on cooldown and
the next respawn lands at a different candidate in the pool. The per-region **count stays
constant** (even-spread is preserved), but the exact positions migrate — so players can't farm
a fixed pattern.

### 3.3 A worked example: why the exponent has to be applied carefully

The exponent knob is a good illustration of how subtle the engine is. A naive integer
allocation defeats it entirely:

- Most item types have a small `nominal`, spread over many eligible regions, so each region's
  ideal share is **less than 1**.
- A deterministic "largest-remainder" rounding then hands the whole budget to the
  **highest-weighted regions** — which are the cities.
- Because `count^exponent` is **monotonic** in building count, changing the exponent rescales
  the weights but **never changes their ranking**. The same cities always win, so the exponent
  appeared to do nothing (measured: city concentration stayed ~54% whether exponent was 1.0 or
  0.1).

The fix: distribute the fractional leftover by **weighted random sampling** (seeded, so still
deterministic per seed) with probability proportional to `count^exponent`. Now a low exponent
flattens the probabilities and rural regions get a fair chance. Summed over thousands of item
types, the aggregate follows the intended `count^exponent` curve. After the fix, the same sweep
shows city concentration of **29.6% / 17.0% / 13.4%** for exponent 1.0 / 0.4 / 0.1 — the knob
works, and loot reaches roughly twice as many map cells.

**Takeaway:** the exponent controls how strongly the economy favors dense areas. High = vanilla-
like city loot; low = scattered, survival-oriented spread.

---

## 4. The data pipeline, end to end

```
types.xml ───────────┬─▶ classification (category / usage / tier / nominal per type)
                     └─▶ suppress ─▶ types_suppressed.xml  (nominal = 0 for managed types,
                                                            so vanilla CE no longer spawns them)
mapgrouppos.xml ─────┐
mapgroupproto.xml ───┴─▶ catalog (buildings + loot slots)
areaflags.map ─────────▶ zones (editable tier grid)
                              │
   distribution engine ◀──────┴── (deterministic, cached as /api/engine/target)
                              │
   Mod LootController ◀───────┘  pulls the target on boot
     maintain loop (every 5s): compare target vs. live loot → refill what's missing
     (respects restock timers + a player-avoid radius + a per-tick spawn budget)
                              │
   Loot on the server: even-spread, villages and cities filled proportionally
                              │  CE hooks (EEOnCECreate / EEDelete)
   Telemetry ─────────────────▶ backend → web panel (spawn history + live current set)
```

Three flows are worth separating:

- **Ingest (offline, run once per vanilla update):** vanilla XML/map files → normalized JSON
  the engine consumes.
- **Spawn (runtime):** the mod pulls the target and keeps the live server matching it.
- **Telemetry (runtime):** the mod streams what spawns and what currently exists back to the
  panel.

---

## 5. Subsystems at a glance

| Subsystem | What it does |
|---|---|
| **Classification** | Parses `types.xml` into a per-type record (category, usage, tier, nominal, restock) and merges your edits on top. The canonical source of truth for the engine. |
| **Spawn Point Catalog** | Normalized "where loot *can* go": building prototypes (slots defined once) + instances (position/yaw). Slots are resolved to world coordinates lazily to keep the data small. |
| **Zone System** | An editable tier raster (512²), seeded from `areaflags.map`, paintable in the panel. Enforce has no runtime API to read a position's tier, so we externalize it. Drives eligibility (military loot only in military zones) and gives the engine its region grid. |
| **Distribution Engine** | The core described in §3. Turns "what types, how much" into "what goes where," deterministically. |
| **Spawn Executor (mod)** | Suppresses vanilla spawning of managed types, pulls the target, and runs the maintain loop that keeps the live server matching it — including migrating loot. |
| **CE Observer** | Passive monitor of every CE spawn over time (spawn history → heatmaps). |
| **Live Loot** | Event-sourced view of the loot currently on the map (not history) → the live map. |
| **Simulation Harness** | Runs the economy offline (no game) to measure distribution quality, sweep parameters, and catch hidden problems in seconds instead of restarting the server. |

---

## 6. The web panel

A single map screen (Leaflet, custom Chernarus satellite tiles) with toggleable layers and
filters:

- **Live Loot layer.** Every loot item currently on the server, rendered on one imperative
  canvas for smooth pan/zoom at 10k+ points. Filter by category, tier, usage, or classname.
  Optional **clustering** (pie-ring bubbles colored by category) or raw points; toggle in the
  sidebar. Click a cluster to zoom in, click a point for its classname and coordinates.
- **Players layer** with movement timeline.
- **Heatmaps** for spawn history and player density.
- **Engine target / catalog points** overlays to inspect what the engine intends vs. where loot
  *can* go.
- **Crosshair overlay** — a dashed cross that follows the cursor with a live DayZ
  `[x, z]` coordinate readout, for picking points precisely.

The panel also hosts the **config editor** (a spreadsheet-style table over ~2,000 types with
inline editing, multi-select filters, bulk edits, and async validation), the **economy profile
editor** (§7), and the **zone paint editor**.

---

## 7. Configuration model

### 7.1 Layered config (per-type)

Config is never edited as XML. Instead:

```
base (auto-generated from types.xml)  ⊕  sparse override (your edits)  =  effective
```

- **Base** is regenerated from `types.xml` — so a new vanilla item type appears automatically.
- **Override** is a sparse JSON of only the fields you changed.
- **Effective** is the field-by-field merge that the engine, the suppressor, and the panel all
  use.

Setting a field back to `null` resets it to the base value. Your edits never get lost when
vanilla files change, and `types.xml` stays an untouched baseline (we only overlay a suppressed
copy with `nominal = 0` for managed types).

### 7.2 Economy profiles (archetypes)

A global **economy profile** scales the whole economy and provides defaults. Pick a preset
archetype or tune fields directly:

| Field | Effect |
|---|---|
| **Loot ×** (`lootMultiplier`) | Global multiplier on every type's nominal. `2.0` = twice the loot, `0.5` = half, `0.05` = near-empty (shop economy). |
| **Exponent** | Density→loot curve (§3.1). Low (0.35) = even / remote gets more; high (0.6) = cities dominate. |
| **Restock ×** | Respawn-rate multiplier. >1 = scarcity, 0 = bulk refill when below the minimum. |
| **Min ratio** | Hysteresis floor. Loot drains to `ratio × count` before a batch refill. |
| **Spot cooldown** | After loot is taken, its spot is locked for N seconds so the respawn lands elsewhere (migration / anti-farm). |
| **Pool factor** | Candidate pool size = `poolFactor × count`. Larger = loot rotates across more positions. |
| **Region (m)** | Region cell size. Small = each village is its own region; large = coarse areas. |
| **Min dist / Count jitter** | Minimum spacing between same-type spawns / ± random count variation per region. |

Built-in archetypes:

- **SuperHardcore** — scarce (loot ×0.3), slow restock, scattered (exponent 0.35), wide rotation.
- **Balanced** — vanilla-ish default.
- **HiLoot** — abundant (loot ×2), fast restock, almost always full.
- **ShopEconomy** — near-empty (loot ×0.05) for shop-based servers.

Any per-type field can override the global profile (e.g. one rare rifle with its own exponent).

> **Note:** changing a profile affects the *target* and *new* spawns. Existing in-game loot does
> not retroactively despawn — it migrates over time via spot cooldown and restock, or you can
> wipe storage / restart for an immediate clean redistribution.

---

## 8. Running it

### Generate artifacts (once, and after vanilla updates)

```bash
cd backend
pnpm ingest:types       # types.xml → classification JSON
pnpm ingest:catalog     # map group files → building + slot catalog
pnpm seed:zones         # areaflags.map → tier grid (then editable in /zones)
pnpm ingest:suppress    # types.xml → types_suppressed.xml (nominal = 0 for managed types)
```

### Offline tuning (no game needed)

```bash
pnpm sim:run -- --seed 1 --players 10 --duration 3600     # one scenario report + JSON
pnpm sim:sweep -- --exponent 0.4,0.5,0.6 --minDist 60,80  # grid → table sorted by distribution loss
```

### Deploy the mod

```bash
# back up and replace the mission's types.xml with the suppressed copy
copy backend\data\types_suppressed.xml <mission>\db\types.xml
bin\server.bat          # DayZ server with the mod + Community Framework dependency
```

### Dev servers

```bash
cd backend  && pnpm dev   # backend  :8081
cd webpanel && pnpm dev   # web panel :5173
```

---

## 9. Key design decisions

- **JSON-first config.** Layered base ⊕ override → effective. XML stays the vanilla baseline,
  not the source of truth for our parameters.
- **No native extension.** DayZ has no `callExtension`; all mod↔backend traffic is HTTP (`RestApi`)
  plus RCon. Community Framework / Dabs Framework are runtime dependencies.
- **Backend computes, mod executes.** The complex algorithm lives in testable TypeScript; the mod
  just spawns finished positions.
- **Raster tier zones, not polygons.** Paint-friendly, O(1) lookup, trivial spot overrides, and a
  natural fit for the `areaflags` grid.
- **Sub-linear region weighting.** Mathematically inverts vanilla clustering (weight `^0.5`
  instead of `^1.0`), with weighted-random allocation so the exponent works even at low counts
  (§3.3).
- **Deterministic engine.** Seeded PRNG everywhere, enabling reproducible targets and regression
  snapshots.

---

## 10. Limitations & known gaps

- **Mixed building + area loot.** A single classname can't be both managed by us (buildings,
  suppressed to `nominal = 0`) and spawned by vanilla in zones/events (e.g. contaminated areas),
  because CE counts globally per classname and suppression is all-or-nothing. The per-type choice
  is "managed ON" (buildings, even-spread, area spawns lost) or "managed OFF" (vanilla handles
  both, no even-spread). True dual-role would require spawning outside CE with our own lifecycle —
  a large feature, deferred. Workaround: use a separate classname variant.
- **Lowering the multiplier live does not shrink existing loot.** The maintain loop tops up toward
  the target; existing loot drains/migrates rather than despawning instantly. Wipe or restart for
  an immediate effect.
- **AI zones and vehicle distribution** (infected/animal/event zones, transport) are out of scope
  for now; the zone system is typed to be extensible later.
- **Some structural budget loss is unavoidable** — item types with no eligible buildings simply
  can't be placed.

---

## 11. Glossary

- **CE (Central Economy):** DayZ's built-in loot/event spawning system.
- **Nominal:** the target count of an item type the economy aims to keep alive.
- **Eligible building:** a building whose usage, category, and tier all match an item type.
- **Region:** a fixed grid cell (default 500m) over which loot is balanced.
- **Exponent:** the sub-linear weight applied to a region's building count; controls city-vs-rural
  bias.
- **TargetGroup:** the engine's output per (type, region) — a count, a restock time, and a pool of
  candidate positions.
- **Migrating loot:** respawning taken items at a different candidate position to prevent farming.
- **Managed type:** an item type whose spawning the framework takes over from vanilla CE.
