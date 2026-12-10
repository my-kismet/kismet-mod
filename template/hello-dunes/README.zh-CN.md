> English: [README.md](./README.md)

# hello-dunes — 最小可跑模板包

MyKismet mod 的最小起点（SSOT 13.12 template）。它覆盖了全部必需面：

- `manifest.json` — 冻结的 13.3 schema（双语 name、locales、author、official）
- 2 个地形（`weight_in_mod_pool` 之和 = 1，可进主图池）
- 1 个结构（cost ≥ thread×5、效果白名单 `scan_radius`、图标 SVG）
- 1 个事件（`tick_probability ≤ 0.0005`、`terrain_any ⊆ 本包地形`、`resource_add ≤ 2`）
- 1 条契约（**单键 goal → 单阶段**，metric 必须在冻结词表内，`reward_kp 1..60`）
- 1 个 NPC 原型（8 官方人格基调之一、can_promise 白名单）
- 内嵌双语叙事（en/zh 键逐键配对、无数字、无禁词）
- `icons/dune_shrine.svg`（纯标记：无 script / foreignObject / on*）

## 三步走（需要游戏源码；没有源码就跳过这一段，直接在网站上传）

```bash
# 1. 本地校验（与线上完全同一份实现，D10）
node packages/mod-cli/bin/kismet-mod.js validate ./docs/sdk/template/hello-dunes

# 2. 打包 + sha256
node packages/mod-cli/bin/kismet-mod.js pack ./docs/sdk/template/hello-dunes

# 3. 本地模拟：用真实引擎生成 3 个示例 chunk，看地形分布
node packages/mod-cli/bin/kismet-mod.js simulate ./docs/sdk/template/hello-dunes.zip
```

改完名、改完文案，把 `slug` 换成你自己的（`^[a-z0-9-]{3,32}$`，全局唯一），
再从 quickstart.md 走完整发布流程。
