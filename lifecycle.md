> 中文版：[lifecycle.zh-CN.md](./lifecycle.zh-CN.md)

# Mod lifecycle — the three-stage pipeline and common rejection reasons

> SSOT 13.1 / 13.13. **Fully automatic: there is no manual promotion and no manual listing**
> (D24). Machine validation is the only entry gate; merging into the mainland is triggered by real
> player data; the only human step is report review (which decides violation or not, never design
> quality).

## 1. Three-stage pipeline

```
submit (POST /v1/mods; a new version on the same slug re-runs validation)
  │
  ▼
validating ──── machine validation failed ─────────► rejected
  │            (schema / numeric bounds / resource whitelist /       (reasons reported
  │             blocked-word regexes / QA 100 scenarios, all          automatically; fix and
  │             automatic within seconds)                             resubmit, unlimited)
  ▼ all green
sandbox (trial area, 0 wait, 0 human review, visible and enable-able server-wide)
  │
  │ within a rolling 30-day window, all of:
  │   · ≥100 independent real players enabled it (same-IP bulk counts as 0.3)
  │   · rating ≥80% (rating accounts must be ≥3 days old, one vote per person)
  │   · 7-day retention ≥25%
  │   · 0 upheld reports
  ▼
mainland (automatically merged into the mainland weight pool §13.8/13.9 + server-wide SSE
  │        celebration announcement + 7-day observation window)
  │                                │
  │ rating <70% for 14 days running │ any 1 upheld report during observation
  ▼                                ▼
sandbox (existing chunks are kept)  rolled back to the sandbox
  │
  │ at any stage: ≥5 upheld reports
  ▼
held (automatically frozen → review: the only human step, 24h SLA)
  │
  ├─ violation upheld ──► retired (delisted)
  └─ no violation ──────► unfrozen at the original stage (report count reset to zero)
```

A mainland mod that receives ≥5 upheld reports is immediately rolled back to the sandbox and frozen
for review (the same path as above).

## 2. Mainland weight (after merging, SSOT 13.8/1A.2, three rings)

```
weight = 0.3 × usage + 0.4 × rating + 0.3 × retention
usage     = min(1, active_players_30d / 100)
rating    = average rating / 5
retention = day-7 returning players / cumulative users (30-day window)
```

| Ring | Range | Official : mod |
|----|------|-----------|
| First weave | dist ≤ 4 | 100 : 0 (mod pool 0%) |
| Near weave | 4 < dist ≤ 12 | 85 : 15 |
| Deep weave | dist > 12 | 60 : 40 |

Inside a pool the weights are normalized, and **a single mod's generation weight is ≤5%** (a global
cap; the deep ring is no exception). The personal enablement layer (sandbox mods) is stacked on top
of every ring: decided independently at 15% per chunk (§13.4).

## 3. Version updates

- A new `version` on the same slug → validation + the QA 100 scenarios run again.
- A patch keeps the accumulated sandbox data; major/minor **reset** the merge-gate data (the 30-day
  window is recalculated).
- Chunks already generated keep their parameters (the world does not roll back); only new chunks
  use the new parameters.

## 4. Common rejection reasons (by frequency)

| Reason | Category | How to fix |
|------|------|--------|
| Missing zh / unpaired en keys (D-16) | i18n | one en and one zh for every narrative key |
| Narrative contains a blocked word (substring hit) | E5001 blocked words | the report names the hit; rewrite per narrative-guide.md |
| Narrative contains digits | QA narrative_clean | write the number in words or delete it |
| `structure_place_total` outside the vocabulary | schema | use `structures_built` (see the conflict note in manifest-reference) |
| `reward_kp` > 60 | §13.10 | 1..60 (official 5/20/60) |
| `terrain_any` references outside terrain | §13.4 | only write ids from this mod's own terrain |
| `tick_probability` > 0.0005 | §13.10 | lower it |
| `resource_add` > 2 | §13.10 | 0..2 per resource |
| cost Σ < thread×5 | §13.10 | raise the cost (prevents zero-cost effect farming) |
| Effect key outside the whitelist | §13.4 | only the four keys (effects-whitelist.md) |
| Terrain/structure/event/contract/NPC over slot | §1A.3 | ≤4/≤3/≤5/≤2/≤1 |
| Package >2MB / single SVG >20KB | §24 | trim the assets |
| `.js/.ts/.wasm/.py/.sh/.exe` or code fields | R6/E5005 | a package is pure data (json/svg/md/txt) |
| SVG with script/foreignObject/on* | R6/E5001 | pure markup icons |
| zip-slip / zip bomb / bad extension | package structure | repack with `kismet-mod pack` |
| Weight Σ > 1.0 | §13.10 | normalize weight_in_mod_pool within the mod |

**Every machine rejection automatically reports each reason** (path + problem + fix). Fix, resubmit,
unlimited times, always free.
