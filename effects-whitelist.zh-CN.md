> English: [effects-whitelist.md](./effects-whitelist.md)

# 效果键白名单（effects-whitelist）——四键与数值边界

> SSOT 13.4：mod 结构效果**仅允许以下四个效果键**，白名单外 → 校验拒绝。
> 数值区间来自 §13.4 / §13.10，运行时另有双保险（越界 → clamp + 审计）。

## 1. 结构 effect 白名单（manifest `structures[].effect`）

| 键 | 区间 | 类型 | 语义（v1 如实说明） |
|----|------|------|---------------------|
| `scan_radius` | 1..2 | 整数 | **已消费（M5）**：结构位于计划起点切比雪夫 ≤2 内时，本次 SCAN 半径 = 2 + 玩家 scan_radius 效果 + Σ(结构 scan_radius)。同一结构族可叠加（无额外上限，SSOT 未规定）。 |
| `resource_bonus` | 0..1 | 小数 | 校验生效。**运行时消费记档 P2**：采集结算的挂点在 worker（与玩家 harvest_bonus 同路），M5 未接线——写进包不会报错，但 v1 不改变产出。 |
| `inventory_capacity` | 25..50 | 整数 | 校验生效。**运行时 inert（沿用 M2 裁决）**：共享背包容量在容量模型落地前恒为 200，官方 spool_depot 的 +50 同样 inert。 |
| `fray_resist` | 0..0.8 | 小数 | 校验生效。**运行时消费记档 P2**：结构级免侵蚀挂点未接线；官方等价语义由 `fray_block_radius`（信标，非白名单键、官方专属）承担。 |

白名单外的任何键（如 `spawn_gold`、`teleport`）→ 直接拒绝，报错列出允许键。
**这是 v1 的执行面边界**：mod 是声明式数据，最坏影响 = 一段文本 + 一个数值
（R6 红线的底气所在）。

## 2. 地形 `fray_resist`（manifest `terrain[].fray_resist`，0..0.8）

**v1 裁决（如实写）**：mod 地形注册为 `infectable:false` + `hpCost:0`——

- fray **不会**传染到 mod 地形（§3.6 规则 2 只感染 `infectable:true` 的地形）；
- 玩家站在 mod 地形上**不扣血**（mod 地形没有官方 fray 的 hpCost）；
- `fray_resist` 值本身作为**抗传染强度声明值**存进 `data.frayResist`，
  供渲染与后续版本（≥ schema_version 2 若引入部分传染）使用。

一句话：**mod 地形 v1 = fray-proof**，`fray_resist` 是"这块地多抗脱线"的
叙事/数值声明，不是当前会做减法的运行时系数。官方地形（fray/deep_fray）
不受此影响。

## 3. 事件效果（manifest `events[].effect`）

| 键 | 区间 | 运行时行为 |
|----|------|-----------|
| `resource_add` | 每资源 0..2 整数 | tick 命中（`tick_probability` ≤ 0.0005 且 chunk 含 `terrain_any` 地形）→ 在本 chunk 确定性选一块产该资源的 tile，`abundance = min(3, +n)`；无匹配 tile → no-op；`narrative_key` 照发 notice。资源闭环恒非负（QA 断言）。 |

`trigger.terrain_any` 是**必填**的地形闸门：本 chunk 无匹配地形 → 事件
动作整个跳过（不产生 notice、不写产量）。

## 4. 地形 resource_bonus → 产出映射

`resource_bonus` 是 0..1 的**加成声明**；引擎取**值最大的键**作为该地形的
产出资源（`resource`），加成值本身 v1 不参与 harvest 公式（P2：与
harvest_bonus 合并结算记档）。≤0（全零）→ 该地形无产出。

## 5. 边界速查

```
scan_radius          1..2   (整数)
resource_bonus       0..1
inventory_capacity   25..50 (整数)
fray_resist          0..0.8
event tick_probability  (0, 0.0005]
event resource_add   0..2   (整数，每资源)
structure cost Σ     ≥ thread×5
weight_in_mod_pool   每项 0..1，mod 内 Σ ≤ 1.0
reward_kp            1..60
```

全部同时受**校验器（上线前）**与**运行时（clamp + 审计日志）**双保险
（SSOT 13.10）。
