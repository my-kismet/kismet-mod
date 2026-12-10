> English: [quickstart.md](./quickstart.md)

# 快速上手（quickstart）——15 分钟发布第一个 mod

> 目标：从模板起步，改成你自己的第一个 mod，然后提交进试玩区
> （Stage 0，0 等待 0 人工）。全程不需要写一行代码（R6：声明式无代码）。
>
> **不需要装任何工具**：改一个 JSON 文件，在网站上传 zip 就行。线上会用同一份
> 实现校验，并逐条告诉你哪一行有问题、怎么改。想本地先跑一遍的，见第 9–11 分钟。

## 前置

- 一个 MyKismet 账号（<https://kismet.my/login>，一次性邮件链接，无密码）
- 想本地校验的话：Node ≥ 22 + 游戏源码（`kismet-mod` 还没上 npm，见 [cli.zh-CN.md](./cli.zh-CN.md)）

## 第 1 分钟：复制模板

模板在这个仓库的 [`template/hello-dunes/`](./template/hello-dunes/README.zh-CN.md)（最小可跑包）。
拿到游戏源码的人，同一份文件也在 `docs/sdk/template/hello-dunes/`。

```bash
cp -r template/hello-dunes ./my-first-mod
cd my-first-mod
```

## 第 2–8 分钟：改成你的织法

只编辑 `manifest.json`：

1. **`slug`** 换成你自己的：`^[a-z0-9-]{3,32}$`、全局唯一、发布后不可改
   （版本更新沿用同 slug）。
2. **`name` / `author` / `version`** —— name 是 en+zh 各一份。
3. **地形**（≤4 个）：`id`、颜色、`weight_in_mod_pool`（mod 内 Σ ≤ 1，
   全 0 = 不进主图池）。规则详见 manifest-reference.md §2。
4. **结构**（可选，≤3）：`cost` Σ ≥ thread×5，`effect` 只允许四键。
5. **事件**（可选，≤5）：`tick_probability ≤ 0.0005`、`terrain_any` 必填且
   ⊆ 本包地形、`resource_add ≤ 2`。
6. **契约**（可选，≤2）：goal **单键**且 ∈ 冻结 11 词表——注意
   `structure_place_total` 会被拒，正确写法 `structures_built`。
7. **叙事**：`narrative.en` 与 `narrative.zh` 逐键配对；**无数字、无禁词**
   （禁词表全文见 narrative-guide.md）。
8. **图标**（可选）：`icons/*.svg`，纯标记（无 script/foreignObject/on*）。

## 第 9–11 分钟：检查（两条路，任选）

**路 A——不装工具（推荐）**：直接跳到第 12 分钟上传。线上校验信息更全，
被拒的报告同样是 `path — problem — fix` 三段式，改完重提不收费、不限次数。

**路 B——手上有游戏源码**（`kismet-mod` 尚未上 npm，所以只能用仓库内路径）：

```bash
node packages/mod-cli/bin/kismet-mod.js validate ./my-first-mod     # 与线上同一份实现
node packages/mod-cli/bin/kismet-mod.js pack ./my-first-mod         # → my-first-mod.zip + sha256
node packages/mod-cli/bin/kismet-mod.js simulate ./my-first-mod.zip # 真实引擎跑 3 个示例 chunk
```

`simulate` 会打印地形分布与 `[mod terrain injected]` 标记——这就是黄金路径
**步 11：本地模拟预览**。注入是概率性的（个人层 15%、深织主图 40%×单 mod
≤5%），3 个 chunk 没看到属正常，报告会说明。

## 第 12–13 分钟：提交

1. 打开 <https://kismet.my/dev> 并登录（没账号就先在 <https://kismet.my/login> 用邮箱进）。
2. 页面上的「提交作品」一栏选择 `my-first-mod.zip` → 上传。
3. 线上会用**同一份实现**重跑校验 + **QA 测试**
   （确定性 / 数值边界 / 双语 / 叙事纯净 / 资源闭环 / 图标六类断言），
   不通过就逐条告诉你 `path — problem — fix`，改完重新上传即可。

（`/mods` 页的「我的作品」里是同一个上传表单。）

## 第 14–15 分钟：发布之后

- 全过 → **立即上架**（sandbox 试玩区，全服可见可启用，0 等待）。
- 被拒 → 报告逐条 `path — problem — fix`，改完重提，无限次免费。
- 想进主图 → 等真实玩家数据攒够闸门（≥100 真人 / ★≥80% / 留存 ≥25% /
  0 成立举报，30 天滚动窗口），引擎自动并入，详见 lifecycle.md。

## 下一步阅读

| 想做的事 | 文档 |
|---------|------|
| 查字段/限额/反例 | manifest-reference.md |
| 写叙事、查禁词 | narrative-guide.md |
| 结构效果与区间 | effects-whitelist.md |
| CLI 细节 / CI 接入 | cli.md |
| 阶段流转与拒因 | lifecycle.md |
