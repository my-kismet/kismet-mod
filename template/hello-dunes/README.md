> 中文版：[README.zh-CN.md](./README.zh-CN.md)

# hello-dunes — the smallest package that runs

The minimal starting point for a MyKismet mod (SSOT 13.12 template). It covers every required
surface:

- `manifest.json` — the frozen 13.3 schema (bilingual name, locales, author, official)
- 2 terrains (`weight_in_mod_pool` sums to 1, so it can enter the mainland pool)
- 1 structure (cost ≥ thread×5, whitelisted effect `scan_radius`, SVG icon)
- 1 event (`tick_probability ≤ 0.0005`, `terrain_any ⊆ this package's terrain`, `resource_add ≤ 2`)
- 1 contract (**single-key goal → single stage**, metric must be in the frozen vocabulary, `reward_kp 1..60`)
- 1 NPC archetype (one of the 8 official personality tones, can_promise whitelist)
- inline bilingual narrative (en/zh keys paired key by key, no digits, no blocked words)
- `icons/dune_shrine.svg` (pure markup: no script / foreignObject / on*)

## Three steps (needs the game source; without it, skip this and upload on the site)

```bash
# 1. local validation (exactly the same implementation as the server, D10)
node packages/mod-cli/bin/kismet-mod.js validate ./docs/sdk/template/hello-dunes

# 2. pack + sha256
node packages/mod-cli/bin/kismet-mod.js pack ./docs/sdk/template/hello-dunes

# 3. local simulation: generate 3 sample chunks with the real engine and inspect the terrain mix
node packages/mod-cli/bin/kismet-mod.js simulate ./docs/sdk/template/hello-dunes.zip
```

Rename things, rewrite the copy, swap the `slug` for your own (`^[a-z0-9-]{3,32}$`, globally
unique), then follow quickstart.md through the full publishing flow.
