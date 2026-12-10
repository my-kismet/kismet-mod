> 中文版：[effects-whitelist.zh-CN.md](./effects-whitelist.zh-CN.md)

# Effect key whitelist — four keys and their numeric bounds

> SSOT 13.4: a mod structure effect may use **only the following four effect keys**; anything
> outside the whitelist → validation rejects it. The numeric ranges come from §13.4 / §13.10, and
> there is a second safety net at runtime (out of range → clamp + audit log).

## 1. Structure effect whitelist (manifest `structures[].effect`)

| Key | Range | Type | Meaning (v1, stated as it is) |
|----|------|------|---------------------|
| `scan_radius` | 1..2 | integer | **Consumed (M5)**: when the structure is within Chebyshev distance ≤2 of the plan's starting tile, this SCAN gets radius = 2 + the player's scan_radius effect + Σ(structure scan_radius). The same structure family stacks (no extra cap; the SSOT does not define one). |
| `resource_bonus` | 0..1 | decimal | Validated. **Runtime consumption is filed as P2**: the harvest settlement hook lives in the worker (the same path as the player's harvest_bonus) and is not wired as of M5 — writing it into a package is not an error, but in v1 it does not change output. |
| `inventory_capacity` | 25..50 | integer | Validated. **Inert at runtime (M2 ruling stands)**: the shared inventory capacity is fixed at 200 until the capacity model lands, so the official spool_depot's +50 is equally inert. |
| `fray_resist` | 0..0.8 | decimal | Validated. **Runtime consumption is filed as P2**: the structure-level erosion-immunity hook is not wired; the equivalent official semantics are carried by `fray_block_radius` (beacons only, not a whitelisted key, official-exclusive). |

Any key outside the whitelist (such as `spawn_gold`, `teleport`) is rejected outright, and the error
lists the allowed keys. **This is the v1 execution boundary**: a mod is declarative data, and the
worst it can do is one piece of text plus one number (which is exactly why the R6 red line holds).

## 2. Terrain `fray_resist` (manifest `terrain[].fray_resist`, 0..0.8)

**v1 ruling, stated as it is**: mod terrain is registered as `infectable:false` + `hpCost:0` —

- fray **does not** spread to mod terrain (§3.6 rule 2 only infects terrain with `infectable:true`);
- a player standing on mod terrain **loses no HP** (mod terrain has none of official fray's hpCost);
- the `fray_resist` value itself is stored in `data.frayResist` as a **declared
  infection-resistance number**, for rendering and for later versions (≥ schema_version 2, if
  partial infection is ever introduced).

In one line: **mod terrain in v1 is fray-proof**, and `fray_resist` is a narrative/numeric statement
of "how well this ground resists unravelling", not a run-time coefficient that subtracts anything
today. Official terrain (fray/deep_fray) is unaffected by this.

## 3. Event effects (manifest `events[].effect`)

| Key | Range | Runtime behavior |
|----|------|-----------|
| `resource_add` | 0..2 integer per resource | On a tick hit (`tick_probability` ≤ 0.0005 and the chunk contains a `terrain_any` terrain) → one tile producing that resource is chosen deterministically in this chunk, `abundance = min(3, +n)`; no matching tile → no-op; `narrative_key` still emits the notice. Resource conservation is always non-negative (QA assertion). |

`trigger.terrain_any` is the **required** terrain gate: if this chunk has no matching terrain, the
event action is skipped entirely (no notice, no yield written).

## 4. Terrain resource_bonus → output mapping

`resource_bonus` is a 0..1 **bonus declaration**; the engine takes the **largest-valued key** as
that terrain's produced resource (`resource`). In v1 the bonus value itself does not enter the
harvest formula (P2: settling it together with harvest_bonus is filed). ≤0 (all zeros) → that
terrain produces nothing.

## 5. Bounds at a glance

```
scan_radius          1..2   (integer)
resource_bonus       0..1
inventory_capacity   25..50 (integer)
fray_resist          0..0.8
event tick_probability  (0, 0.0005]
event resource_add   0..2   (integer, per resource)
structure cost Σ     ≥ thread×5
weight_in_mod_pool   0..1 each, Σ ≤ 1.0 within the mod
reward_kp            1..60
```

All of these are covered twice: by the **validator (before going live)** and at **runtime (clamp +
audit log)** (SSOT 13.10).
