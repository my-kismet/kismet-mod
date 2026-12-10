> 中文版：[manifest-reference.zh-CN.md](./manifest-reference.zh-CN.md)

# manifest.json reference — every field in SSOT 13.3

> The schema is frozen at SSOT §13.3; this page is the **author-facing description plus a set of
> counter-examples**. The validator = `kismet-mod validate` = the server's submission pipeline,
> one implementation (D10). All field names, limits and ranges are authoritative as written here
> and in the error output; every error carries its own `fix:` line.

## 0. Top-level shape

```json
{
  "slug": "weaver-desert",
  "schema_version": "1",
  "name": { "en": "...", "zh": "..." },
  "version": "1.0.0",
  "engine_min": "1.0.0",
  "author": "Your Name",
  "official": false,
  "locales": ["en", "zh"],
  "terrain": [], "structures": [], "events": [], "contracts": [], "npc": [],
  "narrative": { "en": {}, "zh": {} },
  "visual": { "palette": {} },
  "icons": {},
  "i18n": { "en": "narrative/en.json", "zh": "narrative/zh.json" }
}
```

The manifest is a **strict object**: any undeclared field is rejected outright (this is the first
line of defence for the R6 no-code red line — no field can carry executable content).

## 1. Header fields

| Field | Type | Rule |
|------|------|------|
| `slug` | string | `^[a-z0-9-]{3,32}$`, globally unique (version updates reuse the same slug) |
| `schema_version` | string | must be `"1"` for v1; an unknown version → rejected, with a prompt to upgrade the CLI |
| `name` | {en, zh} | 1..80 characters each, non-empty (bilingual is mandatory) |
| `version` | string | semver, e.g. `1.0.0` (major/minor resets the accumulated gate data) |
| `engine_min` | string | semver: the minimum engine version required |
| `author` | string | 1..64 characters |
| `official` | boolean | always `false` for third-party packages; `true` only for official package #0 |
| `locales` | array | must be exactly `["en", "zh"]` (each appearing once) |

## 2. The nine slots (§1A.3 frozen limits)

### terrain (≤4)

```json
{ "id": "sandline", "name_key": "t_sandline", "walkable": true,
  "fray_resist": 0.5, "resource_bonus": { "thread": 1 },
  "color": "#E8D8A8", "weight_in_mod_pool": 0.4 }
```

| Field | Rule |
|------|------|
| `id` | `^[a-z0-9_]{3,32}$`; the engine prefixes it with the namespace `slug:` on registration |
| `name_key` | `^[a-z0-9_]{3,64}$`, points at a narrative key (recommended) |
| `walkable` | boolean; mapped to `passable` on the engine side |
| `fray_resist` | 0..0.8. **v1 semantics**: mod terrain is not eroded by fray and costs no HP (`infectable:false, hpCost:0`); this value is a declared "resistance strength" number, see effects-whitelist.md |
| `resource_bonus` | optional; four resource keys `thread/dye/echo/starlight`, values 0..1. The **key with the largest value** becomes this terrain's produced resource (≤0 = no output) |
| `color` | 6-digit hex `#RRGGBB` |
| `weight_in_mod_pool` | 0..1, **Σ ≤ 1.0 within this mod** (0 = not in the pool) |

### structures (≤3)

```json
{ "id": "dune_altar", "name_key": "s_dune_altar", "cost": { "thread": 8 },
  "effect": { "scan_radius": 1 }, "icon": "icons/dune_altar.svg" }
```

- `cost`: integers ≥0, **Σ ≥ thread×5** (prevents zero-cost effect farming, §13.10).
- `effect`: the **four whitelisted keys** (see effects-whitelist.md); anything outside the ranges is
  rejected: `scan_radius` 1..2 (integer) / `resource_bonus` 0..1 /
  `inventory_capacity` 25..50 (integer) / `fray_resist` 0..0.8.
- `icon`: optional, must be a real `icons/<id>.svg` inside the package.

### events (≤5)

```json
{ "id": "sand_tide", "name_key": "e_sand_tide",
  "trigger": { "tick_probability": 0.0003, "terrain_any": ["sandline"] },
  "effect": { "resource_add": { "dye": 1 } },
  "narrative_key": "n_sand_tide" }
```

- `tick_probability`: >0 and **≤ 0.0005** (§13.10).
- `terrain_any`: **required, at least one entry, and must be ⊆ this mod's own terrain ids**
  (§13.4: a mod event only fires on that mod's terrain; on a chunk with no matching terrain the
  engine tick skips the action entirely).
- `effect.resource_add`: integers **0..2** per resource (§13.10); when it fires, one tile in this
  chunk is chosen that produces that resource, with `abundance = min(3, +n)` (§3.5 cap 3).
- `narrative_key`: points at a narrative key (en+zh).

### contracts (≤2)

```json
{ "id": "weave_the_dunes", "tier": "mid",
  "goal": { "structures_built": 10 }, "reward_kp": 20,
  "name_key": "c_weave_dunes" }
```

- `goal`: **exactly one key** (one goal = one contract stage, M5 ruling).
- The key must be in the frozen 11-word `ContractMetric` vocabulary:
  `harvest_thread` `harvest_dye` `harvest_echo` `harvest_starlight`
  `structures_built` `pledge_points` `tiles_scanned` `chunks_explored`
  `plans_executed` `studies` `talks`.
- `reward_kp`: **1..60** (aligned with the official 5/20/60).
- The goal's value: an integer ≥1.

> ⚠️ **Known spec conflict, on record**: the example in SSOT 13.3 writes
> `"goal": {"structure_place_total": 10}`, which **is not in the vocabulary and the validator
> rejects it**; the fix line tells you `use structures_built`. The correct form is
> `"goal": { "structures_built": 10 }`. The SSOT text is left untouched — this page and the
> validator are authoritative (the engine counts `structures_built`).

### npc (≤1)

```json
{ "id": "dune_hermit", "name_key": "n_dune_hermit", "archetype": "sage",
  "topics": ["sandline", "dune_altar"],
  "can_promise": ["directions", "lore"] }
```

- `archetype`: one of the 8 official personality tones (a lowercase identifier such as `sage`).
- `topics`: ≤24 entries; recommended to reference only this mod's terrain/structure ids (the
  conversation surface).
- `can_promise`: at least one and at most three of `directions` / `lore` / `history`
  (no items, no states, no coordinates).

### narrative (≤200 keys, en+zh paired key by key)

Inline form:

```json
"narrative": { "en": { "n_key": "..." }, "zh": { "n_key": "..." } }
```

Or file form (both may coexist; the validator merges them and then pairs):

```json
"i18n": { "en": "narrative/en.json", "zh": "narrative/zh.json" }
```

Missing zh (or missing en) → rejected (D-16). Text ≤1000 characters, no digits, no blocked words
(see narrative-guide.md).

### visual (palette tokens ≤8)

```json
"visual": { "palette": { "accent": "#C2A15C" } }
```

Values must be hex; at least 1 and at most 8 tokens.

### icons (inline SVG ≤10)

```json
"icons": { "dune_altar": "<svg …>…</svg>" }
```

Inline icons plus `icons/*.svg` files total ≤10. A single file ≤20KB; it must start with `<svg`
and end with `</svg>`; **`<script>`, `<foreignObject>` and inline `on*=` handlers are forbidden**.

## 3. Package-level hard limits

| Item | Limit |
|----|------|
| Package (total bytes after extraction) | ≤ 2,000,000 (§24 MOD_PKG_MAX_BYTES) |
| Files in the package | ≤ 100 |
| Allowed extensions | `.json` `.svg` `.md` `.txt` (everything else is rejected, E5005) |
| Single SVG | ≤ 20,000 bytes |
| Compression ratio | ≤ 200:1 (zip-bomb protection) |

## 4. Counter-examples (each one is a real rejection path)

| # | Counter-example | Reason / fix in short |
|---|------|----------------|
| 1 | `"goal": {"structure_place_total": 10}` | **use structures_built** (outside the vocabulary, see the conflict note above) |
| 2 | `"reward_kp": 100` | above the 60 cap → bring it to 1..60 (official 5/20/60) |
| 3 | `"trigger": {"terrain_any": ["not_mine"]}` | references a terrain id this mod does not declare |
| 4 | `"terrain_any"` missing | required, at least one entry |
| 5 | `"script": "alert(1)"` | undeclared field + R6 code field → remove it |
| 6 | `icons.evil = "<svg onload=…><script>…"` | R6: script / event handler |
| 7 | 5 terrains | nine-slot limit ≤4 |
| 8 | `"locales": ["en"]` | must be exactly en+zh |
| 9 | narrative has only en keys | missing zh, key-by-key pairing fails |
| 10 | `"tick_probability": 0.001` | above 0.0005 |
| 11 | `"resource_add": {"dye": 3}` | ≤2 per resource per event |
| 12 | `"cost": {"thread": 2}` | Σ < thread×5 (zero-cost effect farming) |
| 13 | `"effect": {"spawn_gold": 1}` | effect key outside the whitelist |
| 14 | `weight_in_mod_pool` Σ = 1.2 | Σ ≤ 1.0 within this mod |
| 15 | `payload.js` / `run.sh` in the package | extension whitelist (E5005) |
| 16 | narrative text contains a blocked word (substring hit) | E5001, the report names the hit and suggests a rewrite |
| 17 | `"color": "red"` | must be `#RRGGBB` |
| 18 | path `../../etc/passwd` inside the zip | zip-slip rejection |
| 19 | an entry with a 1000:1 compression ratio | zip-bomb protection |
| 20 | `schema_version: "99"` | upgrade kismet-mod |

## 5. Field → engine mapping (§13.4, for reference)

| manifest | engine registration row |
|----------|-----------|
| terrain.id | `slug:terrain.id` (namespace prevents id collisions across mods) |
| walkable | `passable` |
| resource_bonus, largest key | `resource` (≤0 → null) |
| fray_resist | `frayResist` + `infectable:false, hpCost:0` (v1) |
| color / name_key / weight_in_mod_pool | kept as-is (rendering and pool sampling) |
| event | `{p_per_tick, terrain_any, effect.resource_add, narrative_key}` |
| contract | one-stage ContractTemplate row, badge = `mod:slug:cid` |
| npc | same shape as an official npc row (thread=archetype, text taken from the name_key narrative) |
