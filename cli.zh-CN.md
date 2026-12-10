> English: [cli.md](./cli.md)

# kismet-mod CLI——三命令（cli）

> SDK v1 核心工具。纯 Node ≥22、无构建步骤；**校验规则与线上 100% 同一实现**
> （`@kismet/mod-schema` 共享，D10）——本地过 = 线上过。

## 先说工具在哪（别照抄到一半发现没有）

`kismet-mod` **还没有发布到 npm**。它现在只随游戏仓库一起存在，调用方式是：

```bash
node packages/mod-cli/bin/kismet-mod.js validate <dir|zip>
node packages/mod-cli/bin/kismet-mod.js pack <dir>
node packages/mod-cli/bin/kismet-mod.js simulate <dir|zip>
node packages/mod-cli/bin/kismet-mod.js --help
```

拿不到游戏源码时（绝大多数情况）：**不需要它**。照着
[`template/hello-dunes/`](./template/hello-dunes/README.zh-CN.md) 改 `manifest.json`，在网站
`/dev` 页登录后上传 zip，线上会用同一份实现做校验并逐条告诉你 `path — problem — fix`。

下文用 `kismet-mod <cmd>` 表示这条命令；发布到 npm 之后
`npx kismet-mod <cmd>` 即为同一行为。

退出码：`0` = 通过 / 成功，`1` = 有问题（CI 直接可用）。

## validate `<dir|zip>`

检查顺序：文件数 ≤100 → 包体 ≤2MB → 后缀白名单 → manifest 冻结 schema
（九槽限额 / §13.10 边界 / en+zh 配对 / R6 无代码）→ SVG 规则 → 叙事合并
配对 → 禁词扫描。目录与 zip 结果**逐字节一致**（同一实现，D10）。

```
$ kismet-mod validate ./my-mod
OK ./my-mod
  manifest: valid (schema_version 1)
  files: 5, bytes: 8214 / 2000000
  slots: terrain 2/4, structures 1/3, events 1/5, contracts 1/2, npc 0/1, narrative 8/200, visual 2/8, icons 0/10

$ kismet-mod validate ./my-mod
FAIL ./my-mod: 1 problem(s)
 1. manifest.json contracts.0.goal.structure_place_total — contract goal metric "structure_place_total" is not in the frozen ContractMetric vocabulary — use structures_built (…)
      fix: Fix "contracts.0.goal.structure_place_total" as described above (SSOT 13.3 schema, 13.10 numeric bounds).
```

每个失败都带 `path — problem` 与 `fix:` 两行，按报告改完重跑即可。

## pack `<dir>`

把目录打成 `<dir>.zip`（store 法、条目按路径排序、固定时间戳 → **字节级
可复现**），打印归档 sha256 供提交时核对。排除 `.git` / `node_modules` /
点文件（与 validate 的 walk 完全一致）。

```
$ kismet-mod pack ./my-mod
packed 5 files (8214 bytes) -> ./my-mod.zip
sha256: 3f9c…（64 位十六进制）
```

## simulate `<dir|zip>`

**本地模拟器（P5 地基可自证）**：加载包 → 校验 → 注册官方 Scene #1 行 +
本包命名空间行 → 用**真实引擎** `generateChunk` 生成 3 个示例 chunk
（深织 focus 及其邻块，主图池可达）→ 打印地形分布 / NPC / 池状态。

```
$ kismet-mod simulate ./my-mod.zip
simulate ./my-mod.zip
  pack: my-mod v1.0.0 (official=false)
  registry: terrain 12 (official 10 + mod 2) · structure 6 · npc 9 · event 1 · contract 1
  pools: 2 terrain(s) in pool (mainland ring share 15% near / 40% deep, personal layer 15%)
  chunk (13,13) seed=0xc587…
    terrain: fray×58  deep_fray×52  rocky×46  …
    npc: weaver_azure
  chunk (14,13) seed=0x48ff…  [mod terrain injected]
    terrain: my-mod:sand_dune×254  ruin×2
    npc: none
  …
```

要点：

- 池注入是**概率性**的（个人启用层 15%/chunk；深织主图份额 40% × 单 mod
  ≤5%）——3 个 chunk 没看到 mod 地形属正常，报告会提示。
- `weight_in_mod_pool` 全 0 ⇒ 包主动退出两个池（SSOT 13.9），simulate 会
  明说。
- 模拟器内部用 `module.registerHooks` 把引擎的 `.js` 说明符回退解析到
  `.ts` 源码——**引擎即源码**，没有构建产物与源码漂移问题。

## CI 建议

```yaml
- run: node packages/mod-cli/bin/kismet-mod.js validate ./my-mod   # 与线上同一实现
- run: node packages/mod-cli/bin/kismet-mod.js pack ./my-mod       # 产出 + sha256 留档
# 提交后线上还会自动跑 QA 100 场景（SSOT 13.6），结果公开在作品详情页
```
