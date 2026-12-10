> English: [manifest-reference.md](./manifest-reference.md)

# manifest.json 参考（manifest-reference）——SSOT 13.3 全字段

> schema 冻结于 SSOT §13.3；本页是**面向作者的完整说明 + 反例集**。
> 校验器 = `kismet-mod validate` = 线上提交流水线，同一份实现（D10）。
> 所有字段名、限额、区间以本页与报错信息为准；报错自带 `fix:` 一行。

## 0. 顶层结构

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

manifest 是**严格对象**：出现任何未声明字段一律拒绝（这是 R6 无代码红线的
第一道防线——没有字段能携带可执行内容）。

## 1. 头部字段

| 字段 | 类型 | 规则 |
|------|------|------|
| `slug` | string | `^[a-z0-9-]{3,32}$`，全局唯一（版本更新用同 slug） |
| `schema_version` | string | v1 必须为 `"1"`；不认识的版本 → 拒绝并提示升级 CLI |
| `name` | {en, zh} | 各 1..80 字符，非空（双语强制） |
| `version` | string | semver，如 `1.0.0`（major/minor 会重置并入闸门累计） |
| `engine_min` | string | semver：要求的最低引擎版本 |
| `author` | string | 1..64 字符 |
| `official` | boolean | 第三方包恒为 `false`；`true` 仅 0 号官方包 |
| `locales` | array | 必须恰好 `["en", "zh"]`（各出现一次） |

## 2. 九槽字段（§1A.3 冻结限额）

### terrain（≤4）

```json
{ "id": "sandline", "name_key": "t_sandline", "walkable": true,
  "fray_resist": 0.5, "resource_bonus": { "thread": 1 },
  "color": "#E8D8A8", "weight_in_mod_pool": 0.4 }
```

| 字段 | 规则 |
|------|------|
| `id` | `^[a-z0-9_]{3,32}$`；注册进引擎时自动加命名空间前缀 `slug:` |
| `name_key` | `^[a-z0-9_]{3,64}$`，指向 narrative 键（建议） |
| `walkable` | boolean；引擎侧映射为 `passable` |
| `fray_resist` | 0..0.8。**v1 语义**：mod 地形不被 fray 侵蚀、不扣血（`infectable:false, hpCost:0`），该值为抗传染强度的声明值，详见 effects-whitelist.md |
| `resource_bonus` | 可选；四资源键 `thread/dye/echo/starlight`，值 0..1。**取值最大的键**成为该地形的产出资源（≤0 = 无产出） |
| `color` | 6 位 hex `#RRGGBB` |
| `weight_in_mod_pool` | 0..1，**本 mod 内 Σ ≤ 1.0**（0 = 不进池） |

### structures（≤3）

```json
{ "id": "dune_altar", "name_key": "s_dune_altar", "cost": { "thread": 8 },
  "effect": { "scan_radius": 1 }, "icon": "icons/dune_altar.svg" }
```

- `cost`：整数 ≥0，**Σ ≥ thread×5**（防零成本刷效果，§13.10）。
- `effect`：**白名单四键**（见 effects-whitelist.md），区间外拒绝：
  `scan_radius` 1..2（整数）/ `resource_bonus` 0..1 /
  `inventory_capacity` 25..50（整数）/ `fray_resist` 0..0.8。
- `icon`：可选，必须是包内真实存在的 `icons/<id>.svg`。

### events（≤5）

```json
{ "id": "sand_tide", "name_key": "e_sand_tide",
  "trigger": { "tick_probability": 0.0003, "terrain_any": ["sandline"] },
  "effect": { "resource_add": { "dye": 1 } },
  "narrative_key": "n_sand_tide" }
```

- `tick_probability`：>0 且 **≤ 0.0005**（§13.10）。
- `terrain_any`：**必填、≥1 项，且必须 ⊆ 本 mod 自己的 terrain id**
  （§13.4：mod 事件只在本 mod 地形上触发；引擎 tick 对无匹配地形的 chunk
  直接跳过动作）。
- `effect.resource_add`：每个资源整数 **0..2**（§13.10）；触发时在本 chunk
  选一块产出该资源的 tile，`abundance = min(3, +n)`（§3.5 cap 3）。
- `narrative_key`：指向 narrative 键（en+zh）。

### contracts（≤2）

```json
{ "id": "weave_the_dunes", "tier": "mid",
  "goal": { "structures_built": 10 }, "reward_kp": 20,
  "name_key": "c_weave_dunes" }
```

- `goal`：**恰好一个键**（一个 goal = 一个契约阶段，M5 裁决）。
- 键必须 ∈ 冻结的 11 词表 `ContractMetric`：
  `harvest_thread` `harvest_dye` `harvest_echo` `harvest_starlight`
  `structures_built` `pledge_points` `tiles_scanned` `chunks_explored`
  `plans_executed` `studies` `talks`。
- `reward_kp`：**1..60**（对齐官方 5/20/60）。
- 目标值 `goal` 的值：整数 ≥1。

> ⚠️ **已记档的规格冲突**：SSOT 13.3 示例里写的
> `"goal": {"structure_place_total": 10}` **不在词表内，校验器拒绝**，
> 报错 fix 明确提示 `use structures_built`。正确写法：
> `"goal": { "structures_built": 10 }`。SSOT 原文不动，以本页与
> 校验器为准（引擎按 `structures_built` 计数）。

### npc（≤1）

```json
{ "id": "dune_hermit", "name_key": "n_dune_hermit", "archetype": "sage",
  "topics": ["sandline", "dune_altar"],
  "can_promise": ["directions", "lore"] }
```

- `archetype`：官方 8 人格基调之一（小写标识符，如 `sage`）。
- `topics`：≤24 项，建议只引用本 mod 的地形/结构 id（可谈论面）。
- `can_promise`：`directions` / `lore` / `history` 至少一项、至多三项
  （禁道具、禁状态、禁坐标）。

### narrative（键 ≤200，en+zh 逐键配对）

内嵌写法：

```json
"narrative": { "en": { "n_key": "..." }, "zh": { "n_key": "..." } }
```

或文件写法（两者可并存，校验器合并后配对）：

```json
"i18n": { "en": "narrative/en.json", "zh": "narrative/zh.json" }
```

缺 zh（或缺 en）→ 拒绝（D-16）。文本 ≤1000 字符，无数字、无禁词
（见 narrative-guide.md）。

### visual（调色 token ≤8）

```json
"visual": { "palette": { "accent": "#C2A15C" } }
```

值必须 hex；至少 1 个、至多 8 个 token。

### icons（内嵌 SVG ≤10）

```json
"icons": { "dune_altar": "<svg …>…</svg>" }
```

与 `icons/*.svg` 文件合计 ≤10。单文件 ≤20KB；必须以 `<svg` 开头、
`</svg>` 结尾；**禁止 `<script>`、`<foreignObject>`、`on*=` 内联事件**。

## 3. 包级硬限额

| 项 | 限额 |
|----|------|
| 包体（解压后总字节） | ≤ 2,000,000（§24 MOD_PKG_MAX_BYTES） |
| 包内文件数 | ≤ 100 |
| 允许后缀 | `.json` `.svg` `.md` `.txt`（其余一律拒，E5005） |
| 单 SVG | ≤ 20,000 字节 |
| 解压比 | ≤ 200:1（zip 炸弹防护） |

## 4. 反例集（每条都是真实拒绝路径）

| # | 反例 | 拒因 / fix 要点 |
|---|------|----------------|
| 1 | `"goal": {"structure_place_total": 10}` | **use structures_built**（词表外，见上文冲突说明） |
| 2 | `"reward_kp": 100` | 超 60 上限 → 降到 1..60（官方 5/20/60） |
| 3 | `"trigger": {"terrain_any": ["not_mine"]}` | 引用了本 mod 未声明的地形 id |
| 4 | `"terrain_any"` 缺失 | 必填，至少一项 |
| 5 | `"script": "alert(1)"` | 未声明字段 + R6 代码字段 → 删除 |
| 6 | `icons.evil = "<svg onload=…><script>…"` | R6：script / 事件处理器 |
| 7 | 5 个 terrain | 九槽限额 ≤4 |
| 8 | `"locales": ["en"]` | 必须恰好 en+zh |
| 9 | narrative 只有 en 键 | 缺 zh，逐键配对失败 |
| 10 | `"tick_probability": 0.001` | 超 0.0005 |
| 11 | `"resource_add": {"dye": 3}` | 单事件单资源 ≤2 |
| 12 | `"cost": {"thread": 2}` | Σ < thread×5（零成本刷效果） |
| 13 | `"effect": {"spawn_gold": 1}` | 效果键白名单外 |
| 14 | `weight_in_mod_pool` Σ = 1.2 | 本 mod 内 Σ ≤ 1.0 |
| 15 | 包内 `payload.js` / `run.sh` | 后缀白名单（E5005） |
| 16 | 叙事文本含禁词（子串命中） | E5001，报告给出命中词与改写建议 |
| 17 | `"color": "red"` | 必须 `#RRGGBB` |
| 18 | zip 内路径 `../../etc/passwd` | zip-slip 拒绝 |
| 19 | 压缩比 1000:1 的条目 | zip 炸弹防护 |
| 20 | `schema_version: "99"` | 升级 kismet-mod |

## 5. 字段 → 引擎的映射（§13.4，供参考）

| manifest | 引擎注册行 |
|----------|-----------|
| terrain.id | `slug:terrain.id`（命名空间防跨 mod 撞 id） |
| walkable | `passable` |
| resource_bonus 最大键 | `resource`（≤0 → null） |
| fray_resist | `frayResist` + `infectable:false, hpCost:0`（v1） |
| color / name_key / weight_in_mod_pool | 原样保留（渲染与池采样） |
| event | `{p_per_tick, terrain_any, effect.resource_add, narrative_key}` |
| contract | 1 阶段 ContractTemplate 行，badge = `mod:slug:cid` |
| npc | 官方 npc 行同形状（thread=archetype，文本取 name_key 叙事） |
