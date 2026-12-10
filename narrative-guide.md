> 中文版：[narrative-guide.zh-CN.md](./narrative-guide.zh-CN.md)

# Narrative guide — the Loom metaphor and the positive protocol

> Scope: all user-visible text of a mod — `name` (en/zh), `narrative` (inline or `i18n` files),
> event `narrative_key`, contract `name_key`, NPC text.
> The machine layer (SSOT 13.7) scans this text word by word: **a blocked-word hit = rejected, not
> listed (E5001)**. The rules are fully public, with zero human review and zero discretion. This
> page is that public rule set.

## 1. Wording rules inside the Loom metaphor

MyKismet's world is one enormous Loom: the world is woven from thread and eroded by unravelling.
Your text should live inside that metaphor, not in modern UI language or fantasy clichés:

| Concept | Prefer | Avoid |
|------|---------|------|
| resource thread | thread, yarn, spool (zh: 织线 / 丝线 / 线轴) | gold, coins, currency |
| resource dye | dye, tint, stain (zh: 染料 / 染色) | paint bottle, pigment |
| resource echo | echo, resonance, lingering note (zh: 回响 / 余音) | magic echo, mana |
| resource starlight | starlight (zh: 星光) | stardust, star shards |
| terrain change | weave, weave pattern, darning (zh: 织法 / 织纹 / 织补) | refresh, reroll the map |
| event | the Loom stirring, tide, wind in the threads (zh: 织机的动静 / 潮汐 / 风声) | popup, system message |
| contract | pact, weave-bond (zh: 契 / 织约) | quest, daily, dungeon |
| NPC | weaver, watcher, envoy (zh: 织者 / 守望者 / 使节) | NPC, character, npc dialogue |
| failure / danger | unravelled, worn, coming loose (zh: 脱线 / 磨损 / 松脱) | death, kill, blood, corpse |
| player achievement | your pattern, the figure you wove (zh: 你的纹样 / 你织出的图案) | rank, leaderboard, domination |

**Sentence style**: short lines, room to breathe, a gentle second person ("the thread is still taut"
rather than "you must do this immediately"). Each narrative entry is ≤1000 characters (the schema
cap); event and contract copy reads best at ≤80 characters so it fits one screen.

## 2. Blocked words (published in full; the machine compares them literally)

Matching: **en = case-insensitive substring match; zh = substring match**. A hit on any word means
rejection. Single source of truth: `packages/mod-schema/src/blocked-words.json` (this page is a
mirror at publication time; the repository file wins).

### English (46 words)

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

### Chinese (42 words)

> The entries below are the literal keywords matched against zh-locale text, so they stay in
> Chinese on purpose — they are the wordlist itself, not untranslated prose. One of them,
> `免费KP` ("free KP"), is a mixed-script keyword and is written exactly as the scanner stores it.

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

> The wordlist only grows, never shrinks (guaranteed by repository history). Fixing and resubmitting
> is always free, and a hit is reported item by item in the report (path + matched word + rewrite
> suggestion).

## 3. Positive protocol (v1 narrative red lines)

1. **No digits**: narrative text must not contain Arabic numerals (0-9). QA's `narrative_clean`
   assertion rejects them. Write numbers as words ("three strands") or rewrite the line.
2. **No fear**: no self-harm, threats, discrimination or addiction baiting (the wordlist covers most
   of it; a semantic observation layer also scans and flags, see SSOT 13.7).
3. **Do not impersonate the official team**: do not claim to be official — avoid wording such as
   "official" or "MyKismet 官方认证" ("officially certified by MyKismet"). A mod is a third-party
   weave.
4. **Bilingual key-by-key pairing**: `narrative.en` and `narrative.zh` must have exactly the same
   key set (D-16: a missing zh is rejected outright). Write en or zh first, either order; keep key
   names matching `^[a-z0-9_]+$`.
5. **Brand words**: do not use other products' or trademarks' names (suspected trademarks get
   flagged by the observation layer).
6. **Event copy must survive deterministic replay**: the same event shows the same sentence every
   time it fires — never write time-dependent words such as "just now" or "this time".

## 4. Where event and contract copy lives

- Events: `narrative_key` points at one key in `narrative` (one en, one zh). The engine renders it
  by key when the event fires, passing the parameters `{event}` `{cx}` `{cy}`.
- Contracts: `name_key` works the same way; both the display name and the description come from
  that key (manifest v1 has no separate desc field).
- NPC: `name_key` is both the name and the default TALK response text (one en, one zh).

## 5. Self-check list (before submitting)

- [ ] `kismet-mod validate` passes (it runs the same implementation as the server)
- [ ] en/zh key set diff = 0
- [ ] no digits anywhere in narrative text
- [ ] checked every entry against the blocked-word list above (substring match, mind the case)
- [ ] read the event copy three times: deterministic, positive, inside the Loom metaphor
