> English: [lifecycle.md](./lifecycle.md)

# mod 生命周期（lifecycle）——三阶段流水线与常见拒因

> SSOT 13.1 / 13.13。**全自动：不存在人工晋级、人工上架**（D24）。
> 机器校验是唯一前置闸门；并入主图由真实玩家数据触发；唯一人工环节是
> 举报复审（只判违规与否，不评设计质量）。

## 1. 三阶段流水线图

```
提交 (POST /v1/mods, 同 slug 新 version 重走校验)
  │
  ▼
validating ──── 机器校验未过 ──────────────────────► rejected
  │            （schema/数值边界/资源白名单/禁词正则/     （拒因自动反馈，
  │             QA 100 场景，秒级全自动）                改版重提无限次）
  ▼ 全过
sandbox（试玩区，0 等待 0 人工，全服可见可启用）
  │
  │ 30 天滚动窗口内同时满足：
  │   · ≥100 独立真人玩家启用（同 IP 批量按 0.3 折算）
  │   · 好评率 ≥80%（评分账号 ≥3 日龄，一人一票）
  │   · 7 日留存 ≥25%
  │   · 0 成立举报
  ▼
mainland（自动并入主图权重池 §13.8/13.9 + SSE 全服庆典公告 + 7 天观察期）
  │                                │
  │ 连续 14 天好评率 <70%           │ 观察期内任何 1 个成立举报
  ▼                                ▼
sandbox（保留存量 chunk）      回滚试玩区
  │
  │ 任何阶段：≥5 个成立举报
  ▼
held（自动冻结 → 复审：唯一人工环节，24h SLA）
  │
  ├─ 违规成立 ──► retired（下架）
  └─ 复核不违规 ─► 原阶段解冻（举报计数清零）
```

主图 mod 收到 ≥5 成立举报 → 立即回滚试玩区 + 冻结复审（与上图同路）。

## 2. 主图权重（并入后，SSOT 13.8/1A.2 三环）

```
weight = 0.3 × usage + 0.4 × rating + 0.3 × retention
usage     = min(1, active_players_30d / 100)
rating    = 平均评分 / 5
retention = 第 7 日回访 / 累计使用（30d 窗口）
```

| 环 | 范围 | 官方 : mod |
|----|------|-----------|
| 第一织 | dist ≤ 4 | 100 : 0（mod 池 0%） |
| 近织 | 4 < dist ≤ 12 | 85 : 15 |
| 深织 | dist > 12 | 60 : 40 |

池内按 weight 归一化，**单 mod 生成权重 ≤5%**（全局 cap，深织也不例外）。
个人启用层（sandbox mod）叠加于所有环：15%/chunk 独立判定（§13.4）。

## 3. 版本更新

- 同 slug 新 `version` → 重走校验 + QA 100 场景。
- patch 秒过沙盒数据累计；major/minor **重置**并入闸门数据（30 天窗口重新计算）。
- 已生成 chunk 保留其参数（世界不回滚），新 chunk 才用新参数。

## 4. 常见拒因（按出现频率）

| 拒因 | 类别 | 怎么修 |
|------|------|--------|
| 缺 zh / en 键不配对（D-16） | i18n | 每个 narrative 键 en+zh 各一份 |
| 叙事含禁词（子串命中） | E5001 禁词 | 报告给出命中词；按 narrative-guide.md 改写 |
| 叙事含数字 | QA narrative_clean | 数字改汉字或删 |
| `structure_place_total` 词表外 | schema | 用 `structures_built`（见 manifest-reference 冲突说明） |
| `reward_kp` > 60 | §13.10 | 1..60（官方 5/20/60） |
| `terrain_any` 引用外部地形 | §13.4 | 只写本 mod terrain 里的 id |
| `tick_probability` > 0.0005 | §13.10 | 调小 |
| `resource_add` > 2 | §13.10 | 每资源 0..2 |
| cost Σ < thread×5 | §13.10 | 补成本（防零成本刷效果） |
| 效果键白名单外 | §13.4 | 只允许四键（effects-whitelist.md） |
| 地形/结构/事件/契约/NPC 超槽位 | §1A.3 | ≤4/≤3/≤5/≤2/≤1 |
| 包体 >2MB / 单 SVG >20KB | §24 | 精简素材 |
| `.js/.ts/.wasm/.py/.sh/.exe` 或代码字段 | R6/E5005 | 包 = 纯数据（json/svg/md/txt） |
| SVG 含 script/foreignObject/on* | R6/E5001 | 纯标记图标 |
| zip-slip / zip 炸弹 / 坏后缀 | 包结构 | 用 `kismet-mod pack` 重新打包 |
| 权重 Σ > 1.0 | §13.10 | 本 mod 内 weight_in_mod_pool 归一 |

**机器校验的每次拒绝都会自动反馈逐条拒因**（path + problem + fix），
改版重提无限次、永远免费。
