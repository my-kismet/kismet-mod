> English: [README.md](./README.md)

# MyKismet · 开发者与玩家手册

《MyKismet / The Loom · 织机》是一款**像素风、浏览器里跑的沙盒世界**：你写下计划（比如「往东走三步，砍那棵树」），织机把计划拆成确定性指令执行；每条命都会死，但你点亮的节点会把名字留在墙上。

- 游戏入口：<https://kismet.my/>
- 免注册试玩：<https://kismet.my/> → 「先试玩，免注册」
- 作品目录：<https://kismet.my/mods>
- 作者面板（上传作品）：<https://kismet.my/dev>

这个仓库**只放公开的说明书、规范与模板**。游戏本体（引擎、服务端、前端）的源码不开源，这是有意的选择：世界要能长期稳定地跑，就必须有人能为它的规则负责。

---

## 一、怎么玩（30 秒读完）

1. **打开网站，点「先试玩，免注册」** —— 不需要邮箱，立刻拿到一个角色。
2. **在计划框里用一句话说你要做什么** —— 中文英文都行，例如：
   - `往东走 2 格，采一次线`
   - `在这里建一座纺锤仓`
   - `向四周扫描一次`
3. **看结果** —— 织机会告诉你它到底执行了什么、消耗了什么、还剩几条命与几点行动力。

每天的行动力有限（UTC 0 点重置，北京时间 8 点），命运点（KP）也会随着写计划消耗。想要长期账号（角色、纪念墙、作品发布）时用邮箱登录即可——登录方式是**一次性邮件链接**，没有密码要记。

---

## 二、怎么参与开发（不写代码）

mod 是**声明式**的：一份 `manifest.json` 描述地形、结构、事件、契约与叙事文本，不需要写逻辑代码（引擎按白名单执行）。

- **15 分钟上手**：[`quickstart.zh-CN.md`](./quickstart.zh-CN.md)
- **字段逐条解释**：[`manifest-reference.zh-CN.md`](./manifest-reference.zh-CN.md)
- **效果白名单**（你能改什么、不能改什么）：[`effects-whitelist.zh-CN.md`](./effects-whitelist.zh-CN.md)
- **叙事写法**：[`narrative-guide.zh-CN.md`](./narrative-guide.zh-CN.md)
- **生命周期**（试玩区 → 主陆 → 下架）：[`lifecycle.zh-CN.md`](./lifecycle.zh-CN.md)
- **可直接复制的模板**：[`template/hello-dunes/README.zh-CN.md`](./template/hello-dunes/README.zh-CN.md)（含 manifest、图标、README）

### 提交作品（现在就能做）

1. 照 [`template/hello-dunes/`](./template/hello-dunes/README.zh-CN.md) 改 `manifest.json`；
2. 把目录打成 zip（≤2 MB，≤100 个文件）；
3. 登录后打开 <https://kismet.my/dev>，在「提交作品」处选择 zip 上传。

线上会用与服务端**同一份实现**重跑校验 + QA 断言，被拒时逐条告诉你 `path — problem — fix`，改完重新上传即可，不收费、不限次数。试玩区（Stage 0）**0 等待 0 人工**，全服可见可启用。

### 工具现状（如实说明）

`kismet-mod` 命令行工具（validate / pack / simulate）**目前还没有发布到 npm**，它只随游戏仓库存在。所以：

- **不需要它也能做完全部流程**：改 JSON → 网站上传 → 看报告 → 改 → 再上传。
- 手上有游戏源码、想在本地先跑一遍的：`node packages/mod-cli/bin/kismet-mod.js validate|pack|simulate <dir>`，行为规范见 [`cli.zh-CN.md`](./cli.zh-CN.md)。

---

## 三、这个仓库里有什么

```
quickstart.md          15 分钟从模板到提交
manifest-reference.md  manifest 字段逐条（含取值范围与默认值）
effects-whitelist.md   结构/事件可用的效果键（白名单，其余一律无效）
lifecycle.md           作品从提交到下架的六个阶段与审核标准
narrative-guide.md     叙事文本的写法与禁忌
cli.md                 命令行工具的命令、参数与退出码（行为规范）
template/hello-dunes/  最小可跑的示例 mod
```

## 四、反馈与问题

- 玩法、平衡、世界规则的问题：开 issue，标题写清「玩法」。
- mod 规范与文档的问题：开 issue，标题写清「文档」。
- 想投放广告 / 商务：<mailto:loom-report@kismet.my>。
- 安全问题：**不要开公开 issue**，发邮件到 `security@kismet.my`。

## 五、边界

- 本仓库内容（文档与模板）可自由取用与修改用于你自己的 mod；游戏本体源码不在本仓库、也不对外发布。
- 我们不会要求你提供密码；登录永远只有「一次性邮件链接」与「会话密钥」两种方式。任何向你索要密码的都不是我们。
