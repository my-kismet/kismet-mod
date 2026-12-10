> 中文版：[cli.zh-CN.md](./cli.zh-CN.md)

# kismet-mod CLI — three commands (cli)

> The core SDK v1 tool. Plain Node ≥22, no build step; **validation rules are 100% the same
> implementation as the server** (`@kismet/mod-schema` is shared, D10) — passing locally means
> passing on the server.

## First, where the tool actually is (so you do not copy commands that do not exist)

`kismet-mod` **is not published to npm yet**. Right now it only ships inside the game repository,
and is invoked as:

```bash
node packages/mod-cli/bin/kismet-mod.js validate <dir|zip>
node packages/mod-cli/bin/kismet-mod.js pack <dir>
node packages/mod-cli/bin/kismet-mod.js simulate <dir|zip>
node packages/mod-cli/bin/kismet-mod.js --help
```

If you cannot get the game source (the vast majority of cases): **you do not need it**. Copy
[`template/hello-dunes/`](./template/hello-dunes/), edit `manifest.json`, sign in on the site's
`/dev` page and upload the zip. The server validates with the same implementation and returns
`path — problem — fix` per problem.

Below, `kismet-mod <cmd>` stands for that command line; once it is published to npm,
`npx kismet-mod <cmd>` behaves identically.

Exit codes: `0` = passed / succeeded, `1` = there are problems (usable directly in CI).

## validate `<dir|zip>`

Check order: file count ≤100 → package size ≤2MB → extension whitelist → frozen manifest schema
(nine-slot limits / §13.10 bounds / en+zh pairing / R6 no code) → SVG rules → narrative merge
pairing → blocked-word scan. Directory and zip produce **byte-identical** results (same
implementation, D10).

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

Every failure comes with a `path — problem` line and a `fix:` line. Apply the report and rerun.

## pack `<dir>`

Packs a directory into `<dir>.zip` (store method, entries sorted by path, fixed timestamps →
**byte-for-byte reproducible**) and prints the archive sha256 so you can compare it when
submitting. Excludes `.git` / `node_modules` / dotfiles (exactly the same walk as validate).

```
$ kismet-mod pack ./my-mod
packed 5 files (8214 bytes) -> ./my-mod.zip
sha256: 3f9c…   (the real output is just the digest, 64 hex characters)
```

## simulate `<dir|zip>`

**Local simulator (the P5 foundation proving itself)**: load the package → validate → register the
official Scene #1 rows + this package's namespaced rows → generate 3 sample chunks with the **real
engine** `generateChunk` (the deep focus chunk and its neighbours, mainland pool reachable) → print
terrain distribution / NPC / pool status.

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

Key points:

- Pool injection is **probabilistic** (personal enablement layer 15% per chunk; deep mainland share
  40% × ≤5% per mod) — not seeing mod terrain in 3 chunks is normal, and the report mentions it.
- If every `weight_in_mod_pool` is 0, the package opts out of both pools (SSOT 13.9), and simulate
  says so explicitly.
- Internally the simulator uses `module.registerHooks` to fall back from the engine's `.js`
  specifiers to the `.ts` sources — **the engine is the source**, so there is no build artifact
  drifting away from it.

## CI suggestions

```yaml
- run: node packages/mod-cli/bin/kismet-mod.js validate ./my-mod   # same implementation as the server
- run: node packages/mod-cli/bin/kismet-mod.js pack ./my-mod       # produce artifact + keep sha256
# after submission the server also runs the 100-scenario QA suite (SSOT 13.6); results are public on the mod detail page
```
