> 中文版：[quickstart.zh-CN.md](./quickstart.zh-CN.md)

# Quickstart — publish your first mod in 15 minutes

> Goal: start from the template, turn it into your first mod, and submit it to the sandbox
> (Stage 0: 0 wait, 0 human review). You never write a line of code (R6: declarative, no code).
>
> **No tools to install**: edit one JSON file and upload the zip on the site. The server
> validates with the same implementation and tells you, line by line, what is wrong and how
> to fix it. If you want to run it locally first, see minutes 9–11.

## Before you start

- A MyKismet account (<https://kismet.my/login>, one-time email link, no password)
- For local validation: Node ≥ 22 + the game source (`kismet-mod` is not published to npm yet, see [cli.md](./cli.md))

## Minute 1: copy the template

The template lives in this repository at [`template/hello-dunes/`](./template/hello-dunes/) (the smallest package that runs).
If you have the game source, the same files are also at `docs/sdk/template/hello-dunes/`.

```bash
cp -r template/hello-dunes ./my-first-mod
cd my-first-mod
```

## Minutes 2–8: make it your own

You only edit `manifest.json`:

1. **`slug`** — pick your own: `^[a-z0-9-]{3,32}$`, globally unique, cannot change after publishing
   (version updates keep the same slug).
2. **`name` / `author` / `version`** — `name` comes in both en and zh.
3. **Terrain** (≤4): `id`, color, `weight_in_mod_pool` (Σ ≤ 1 within the mod;
   all zeros = not in the mainland pool). Full rules in manifest-reference.md §2.
4. **Structures** (optional, ≤3): `cost` Σ ≥ thread×5, `effect` may only use the four whitelisted keys.
5. **Events** (optional, ≤5): `tick_probability ≤ 0.0005`, `terrain_any` is required and
   must be ⊆ this package's terrain, `resource_add ≤ 2`.
6. **Contracts** (optional, ≤2): `goal` takes **exactly one key** and it must be in the frozen
   11-word vocabulary — note that `structure_place_total` is rejected; the correct key is
   `structures_built`.
7. **Narrative**: `narrative.en` and `narrative.zh` must be paired key by key; **no digits, no blocked words**
   (the full word list is in narrative-guide.md).
8. **Icons** (optional): `icons/*.svg`, pure markup (no script/foreignObject/on*).

## Minutes 9–11: check it (two routes, pick one)

**Route A — install nothing (recommended)**: skip straight to minute 12 and upload. The server-side
validation is more complete, and a rejection report is the same three-part `path — problem — fix`;
fix and resubmit, free, unlimited times.

**Route B — you have the game source** (`kismet-mod` is not on npm yet, so only the in-repo path works):

```bash
node packages/mod-cli/bin/kismet-mod.js validate ./my-first-mod     # same implementation as the server
node packages/mod-cli/bin/kismet-mod.js pack ./my-first-mod         # → my-first-mod.zip + sha256
node packages/mod-cli/bin/kismet-mod.js simulate ./my-first-mod.zip # run 3 sample chunks on the real engine
```

`simulate` prints the terrain distribution and the `[mod terrain injected]` marker — this is
**step 11 of the golden path: local simulation preview**. Injection is probabilistic (personal
layer 15%; deep mainland share 40% × ≤5% per mod), so not seeing your terrain in 3 chunks is
normal; the report says so.

## Minutes 12–13: submit

1. Open <https://kismet.my/dev> and sign in (no account yet? sign in with your email at <https://kismet.my/login>).
2. In the "提交作品" (submit a mod) section, choose `my-first-mod.zip` → upload.
3. The server re-runs validation + **QA tests** with **the same implementation**
   (six assertion families: determinism / numeric bounds / bilingual / narrative purity /
   resource conservation / icons). Anything that fails comes back as
   `path — problem — fix`; fix and upload again.

(The "我的作品" (my mods) section on `/mods` shows the same upload form.)

## Minutes 14–15: after publishing

- All green → **live immediately** (sandbox, visible and enable-able for the whole server, 0 wait).
- Rejected → the report lists `path — problem — fix` per item; fix and resubmit, free, unlimited.
- Want the mainland → wait until real player data clears the gate (≥100 real players / ★≥80% /
  retention ≥25% / 0 upheld reports, over a rolling 30-day window); the engine merges you in
  automatically. Details in lifecycle.md.

## Further reading

| What you want | Document |
|---------|------|
| Fields, limits, counter-examples | manifest-reference.md |
| Writing narrative, blocked words | narrative-guide.md |
| Structure effects and ranges | effects-whitelist.md |
| CLI details / CI integration | cli.md |
| Stage transitions and rejection reasons | lifecycle.md |
