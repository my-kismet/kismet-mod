> 中文版：[README_CN.md](./README_CN.md)

# MyKismet · Developer and Player Handbook

《MyKismet / The Loom · 织机》is a **pixel-art sandbox world that runs in your browser**: you write a plan (for example "walk three tiles east and chop that tree"), and the Loom breaks the plan into deterministic instructions and executes them. Every character dies eventually, but the nodes you light up keep your name on the wall.

- Game: <https://kismet.my/>
- Free trial without an account: <https://kismet.my/> → "先试玩，免注册" (try it first, no signup)
- Mod catalogue: <https://kismet.my/mods>
- Author dashboard (upload mods): <https://kismet.my/dev>

This repository holds **only the public documentation, specs and templates**. The game itself (engine, server, frontend) is not open source, and that is deliberate: a world that has to run reliably for years needs someone who is accountable for its rules.

---

## 1. How to play (30-second read)

1. **Open the site and click "先试玩，免注册"** — no email needed, you get a character immediately.
2. **Describe what you want to do in one line in the plan box** — English or Chinese both work, for example:
   - `walk 2 tiles east, harvest thread once`
   - `build a spindle warehouse here`
   - `scan the surrounding area once`
3. **Read the result** — the Loom tells you exactly what it executed, what it consumed, and how many lives and action points you have left.

Action points are limited per day (reset at 00:00 UTC, 08:00 Beijing time), and fate points (KP) are spent as you write plans. When you want a long-lived account (characters, memorial wall, publishing mods), sign in with your email — sign-in is a **one-time email link**, there is no password to remember.

---

## 2. How to contribute (without writing code)

Mods are **declarative**: a single `manifest.json` describes terrain, structures, events, contracts and narrative text. No logic code is needed — the engine executes a whitelist.

- **15-minute intro**: [`quickstart.md`](./quickstart.md)
- **Every field explained**: [`manifest-reference.md`](./manifest-reference.md)
- **Effect whitelist** (what you can and cannot change): [`effects-whitelist.md`](./effects-whitelist.md)
- **Writing narrative**: [`narrative-guide.md`](./narrative-guide.md)
- **Lifecycle** (sandbox → mainland → retired): [`lifecycle.md`](./lifecycle.md)
- **Template you can copy**: [`template/hello-dunes/`](./template/hello-dunes/) (manifest, icons and README included)

### Submit a mod (you can do this today)

1. Copy [`template/hello-dunes/`](./template/hello-dunes/) and edit `manifest.json`;
2. Zip the directory (≤2 MB, ≤100 files);
3. Sign in, open <https://kismet.my/dev>, and upload the zip under "提交作品" (submit a mod).

The server re-runs validation + QA assertions using **the same implementation** it runs in production. If your package is rejected you get one line per problem in the form `path — problem — fix`; fix it and upload again. No fee, no limit on attempts. The sandbox (Stage 0) is **0 wait, 0 human review**, visible and enable-able for the whole server.

### Tooling status (stated plainly)

The `kismet-mod` command-line tool (validate / pack / simulate) is **not published to npm yet**; it only exists inside the game repository. So:

- **You do not need it to complete the whole flow**: edit JSON → upload on the site → read the report → fix → upload again.
- If you do have the game source and want to run things locally: `node packages/mod-cli/bin/kismet-mod.js validate|pack|simulate <dir>`. The behavior spec is in [`cli.md`](./cli.md).

---

## 3. What is in this repository

```
quickstart.md          15 minutes from template to submission
manifest-reference.md  every manifest field (with ranges and defaults)
effects-whitelist.md   effect keys available to structures/events (whitelist; anything else is void)
lifecycle.md           the six stages from submission to retirement, plus review criteria
narrative-guide.md     how to write narrative text, and what to avoid
cli.md                 command-line tool: commands, arguments and exit codes (behavior spec)
template/hello-dunes/  the smallest mod that runs
```

## 4. Feedback and questions

- Gameplay, balance, world-rule questions: open an issue with "gameplay" in the title.
- Mod spec and documentation questions: open an issue with "docs" in the title.
- Advertising / business: <mailto:loom-report@kismet.my>.
- Security: **do not open a public issue**; email `security@kismet.my`.

## 5. Boundaries

- Everything here (documentation and templates) is free to take and modify for your own mod. The game source is not in this repository and is not published.
- We will never ask for your password. Sign-in is only ever a **one-time email link** or a **session key**. Anyone who asks you for a password is not us.
