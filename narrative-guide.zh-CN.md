> English: [narrative-guide.md](./narrative-guide.md)

# 叙事指南（narrative-guide）——织机隐喻与正向协议

> 适用范围：mod 的全部用户可见文本——`name`（en/zh）、`narrative`（内嵌或
> `i18n` 文件）、事件 `narrative_key`、契约 `name_key`、NPC 文本。
> 机器层（SSOT 13.7）会逐字扫描这些文本：**禁词命中 = 拒绝上架（E5001）**，
> 规则完全公开、零人工零裁量。本页就是那份公开规则。

## 1. 织机隐喻措辞规范

MyKismet 的世界观是一台巨大的织机（The Loom），世界由线织成、由脱线侵蚀。
你的文本应该活在这个隐喻里，而不是现代 UI 或奇幻俗套里：

| 概念 | 推荐说法 | 避免 |
|------|---------|------|
| 资源 thread | 织线 / 丝线 / 线轴 | 金币、点券、货币 |
| 资源 dye | 染料 / 染色 | 颜料瓶、颜料 |
| 资源 echo | 回响 / 余音 | 魔法回声、灵力 |
| 资源 starlight | 星光 | 星尘、星碎 |
| 地形变化 | 织法 / 织纹 / 织补 | 刷新、重开图 |
| 事件 | 织机的动静 / 潮汐 / 风声 | 弹窗、系统提示 |
| 契约 | 契 / 织约 | 任务、日常、副本 |
| NPC | 织者 / 守望者 / 使节 | NPC、角色、npc 对话 |
| 失败/危险 | 脱线、磨损、松脱 | 死亡、杀戮、血、尸体 |
| 玩家成就 | 你的纹样 / 你织出的图案 | 段位、冲榜、吊打 |

**句式建议**：短句、留白、第二人称温和（"线还绷着"而不是"你必须立刻"）。
每条叙事 ≤ 1000 字符（schema 上限），事件/契约文案建议 ≤ 80 字符一屏读完。

## 2. 禁词表（全文公布，机器扫描逐字比对）

匹配方式：**en 大小写不敏感子串匹配；zh 子串匹配**。命中任一词即拒绝。
词表唯一源：`packages/mod-schema/src/blocked-words.json`（本页为发布时镜像，
以仓库文件为准）。

### 英文（46 词）

- `casino`
- `gambling`
- `gamble`
- `pornography`
- `scam`
- `spam`
- `phishing`
- `malware`
- `lottery`
- `payday loan`
- `crypto airdrop`
- `free money`
- `get rich quick`
- `buy followers`
- `clickbait`
- `hate speech`
- `terrorist`
- `drug dealing`
- `counterfeit`
- `bootleg`
- `pyramid scheme`
- `money laundering`
- `hacker`
- `cracked software`
- `nsfw`
- `escort service`
- `free kp`
- `click here now`
- `guaranteed win`
- `cheap kp`
- `account for sale`
- `porn`
- `xxx`
- `casino bonus`
- `crypto giveaway`
- `spam link`
- `hack tool`
- `kill yourself`
- `retard`
- `idiot`
- `moron`
- `shut up`
- `trash talk`
- `uninstall`
- `noob`
- `loser`

### 中文（42 词）

- 赌博
- 诈骗
- 刷单
- 外挂
- 色情
- 毒品
- 代练
- 私服
- 木马
- 病毒
- 洗钱
- 传销
- 博彩
- 高利贷
- 办证
- 发票代开
- 枪支
- 爆炸物
- 自杀
- 人口贩卖
- 走私
- 假币
- 卖淫
- 恐怖袭击
- 杀你
- 去死
- 废物
- 傻逼
- 脑残
- 滚开
- 滚蛋
- 垃圾游戏
- 骗子
- 免费KP
- 加微信
- 自残
- 汉奸
- 狗东西
- 贱人
- 狗屎
- 封你号
- 智障

> 词表只增不减的语义由仓库 history 保证；改版重提永远免费，命中拒因会在
> 报告里逐条给出（路径 + 命中词 + 改写建议）。

## 3. 正向协议（v1 叙事红线）

1. **无数字**：叙事文本中不出现阿拉伯数字（0-9）。QA 的 `narrative_clean`
   断言会拒绝。数字一律用汉字（"三根线"）或完全改写。
2. **无恐吓**：不写自残、威胁、歧视、成瘾诱导（词表已覆盖大部分；语义层
   还有观察层 LLM 扫描打标，见 SSOT 13.7）。
3. **不冒充官方**：不出现"官方""MyKismet 官方认证"等字样；mod 是第三方织法。
4. **双语逐键配对**：`narrative.en` 与 `narrative.zh` 的键集必须完全相同
   （D-16：缺 zh 直接拒绝）。先写 en 还是先写 zh 都行，键名保持
   `^[a-z0-9_]+$`。
5. **品牌词**：不使用其他产品/商标名（商标嫌疑会被观察层标注）。
6. **事件文案必须经得起确定性重放**：同一事件每次触发显示同一句话——
   不要在文案里写"刚刚""本次"这类依赖真实时间的词。

## 4. 事件与契约文案的位置

- 事件：`narrative_key` 指向 `narrative` 里的一条键（en/zh 各一份）。
  引擎触发时按键渲染，参数 `{event}` `{cx}` `{cy}` 会传入。
- 契约：`name_key` 同理；契约的展示名与描述都取自该键（manifest v1 没有
  独立 desc 字段）。
- NPC：`name_key` 既是名字也是 TALK 的默认回应文本（en/zh 各一份）。

## 5. 自查清单（提交前）

- [ ] `kismet-mod validate` 通过（它跑的就是线上同一份实现）
- [ ] en/zh 键集 diff = 0
- [ ] 所有叙事文本无数字
- [ ] 逐条比对上面的禁词表（子串匹配，注意大小写）
- [ ] 事件文案读三遍：确定性、正向、织机隐喻
