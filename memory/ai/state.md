# AI 状态快照

> 由 `.githooks/pre-commit` 调用 `tools/memory/update.py` 自动生成；请勿手改。

- 更新时间：2026-12-09T18:19:46+08:00
- 分支：main
- 项目版本：0.1.0

## 本次提交（暂存）

```text
M	README.md
M	README.zh-CN.md
M	data/names/abilities.json
M	data/names/heroes.json
M	data/names/items.json
M	data/names/meta.json
M	data/names/talents.json
M	memory/ai/changelog.md
M	memory/ai/context.md
M	memory/dota-abilities.md
M	memory/dota-heroes.md
M	memory/dota-images.md
M	memory/dota-items.md
M	memory/dota-talents.md
M	tools/names/issues.txt
M	tools/names/report.md
A	ui/public/assets/abilities/beastmaster_summon_thunderhide.png
A	ui/public/assets/abilities/chaos_knight_armageddon.png
A	ui/public/assets/abilities/chaos_knight_armageddons_flank_end.png
A	ui/public/assets/abilities/dazzle_through_the_realm.png
A	ui/public/assets/abilities/lycan_pack_hunter.png
A	ui/public/assets/abilities/meepo_fling_release.png
A	ui/public/assets/abilities/nyx_assassin_scarab_metabolism.png
A	ui/public/assets/abilities/undying_bite.png
A	ui/public/assets/abilities/weaver_time_lapse_ally.png
A	ui/public/assets/items/item_balmhook.png
A	ui/public/assets/items/item_berserkers_sabatons.png
A	ui/public/assets/items/item_bloodslinger.png
A	ui/public/assets/items/item_brick.png
A	ui/public/assets/items/item_caduceus.png
A	ui/public/assets/items/item_helm_of_the_hivemind.png
A	ui/public/assets/items/item_horn_of_battle.png
A	ui/public/assets/items/item_horn_of_battle_greater.png
A	ui/public/assets/items/item_red_ledger.png
A	ui/public/assets/items/item_ristuls_devotion.png
A	ui/public/assets/items/item_skypiercer.png
A	ui/public/assets/items/item_starforge.png
A	ui/public/assets/items/item_stygian_desolator.png
A	ui/public/assets/items/item_vile_phial.png
M	ui/public/assets/manifest.json
M	ui/src/lib/teamfights.ts
```

### 变更统计

```text
README.md                                          |    2 +-
 README.zh-CN.md                                    |    2 +-
 data/names/abilities.json                          | 3122 ++++++++++----------
 data/names/heroes.json                             |   34 +-
 data/names/items.json                              |  984 ++++--
 data/names/meta.json                               |   18 +-
 data/names/talents.json                            | 2389 +++++++--------
 memory/ai/changelog.md                             |   10 +
 memory/ai/context.md                               |    3 +-
 memory/dota-abilities.md                           |   24 +-
 memory/dota-heroes.md                              |   12 +-
 memory/dota-images.md                              |   14 +-
 memory/dota-items.md                               |  260 +-
 memory/dota-talents.md                             |  456 +--
 tools/names/issues.txt                             |   42 +-
 tools/names/report.md                              |   14 +-
 .../abilities/beastmaster_summon_thunderhide.png   |  Bin 0 -> 32464 bytes
 .../assets/abilities/chaos_knight_armageddon.png   |  Bin 0 -> 4934 bytes
 .../chaos_knight_armageddons_flank_end.png         |  Bin 0 -> 16577 bytes
 .../assets/abilities/dazzle_through_the_realm.png  |  Bin 0 -> 32171 bytes
 ui/public/assets/abilities/lycan_pack_hunter.png   |  Bin 0 -> 5127 bytes
 ui/public/assets/abilities/meepo_fling_release.png |  Bin 0 -> 33749 bytes
 .../abilities/nyx_assassin_scarab_metabolism.png   |  Bin 0 -> 34701 bytes
 ui/public/assets/abilities/undying_bite.png        |  Bin 0 -> 33156 bytes
 .../assets/abilities/weaver_time_lapse_ally.png    |  Bin 0 -> 34960 bytes
 ui/public/assets/items/item_balmhook.png           |  Bin 0 -> 11474 bytes
 .../assets/items/item_berserkers_sabatons.png      |  Bin 0 -> 13051 bytes
 ui/public/assets/items/item_bloodslinger.png       |  Bin 0 -> 13563 bytes
 ui/public/assets/items/item_brick.png              |  Bin 0 -> 11874 bytes
 ui/public/assets/items/item_caduceus.png           |  Bin 0 -> 17270 bytes
 .../assets/items/item_helm_of_the_hivemind.png     |  Bin 0 -> 14966 bytes
 ui/public/assets/items/item_horn_of_battle.png     |  Bin 0 -> 15833 bytes
 .../assets/items/item_horn_of_battle_greater.png   |  Bin 0 -> 13481 bytes
 ui/public/assets/items/item_red_ledger.png         |  Bin 0 -> 13162 bytes
 ui/public/assets/items/item_ristuls_devotion.png   |  Bin 0 -> 14436 bytes
 ui/public/assets/items/item_skypiercer.png         |  Bin 0 -> 13240 bytes
 ui/public/assets/items/item_starforge.png          |  Bin 0 -> 15665 bytes
 ui/public/assets/items/item_stygian_desolator.png  |  Bin 0 -> 17434 bytes
 ui/public/assets/items/item_vile_phial.png         |  Bin 0 -> 13482 bytes
 ui/public/assets/manifest.json                     |   19 +-
…（其余 2 行省略）
```

## 工作区未提交

```text
M  README.md
M  README.zh-CN.md
M  data/names/abilities.json
M  data/names/heroes.json
M  data/names/items.json
M  data/names/meta.json
M  data/names/talents.json
M  memory/ai/changelog.md
M  memory/ai/context.md
 M memory/ai/state.md
M  memory/dota-abilities.md
M  memory/dota-heroes.md
M  memory/dota-images.md
M  memory/dota-items.md
M  memory/dota-talents.md
M  tools/names/issues.txt
M  tools/names/report.md
A  ui/public/assets/abilities/beastmaster_summon_thunderhide.png
A  ui/public/assets/abilities/chaos_knight_armageddon.png
A  ui/public/assets/abilities/chaos_knight_armageddons_flank_end.png
A  ui/public/assets/abilities/dazzle_through_the_realm.png
A  ui/public/assets/abilities/lycan_pack_hunter.png
A  ui/public/assets/abilities/meepo_fling_release.png
A  ui/public/assets/abilities/nyx_assassin_scarab_metabolism.png
A  ui/public/assets/abilities/undying_bite.png
A  ui/public/assets/abilities/weaver_time_lapse_ally.png
A  ui/public/assets/items/item_balmhook.png
A  ui/public/assets/items/item_berserkers_sabatons.png
A  ui/public/assets/items/item_bloodslinger.png
A  ui/public/assets/items/item_brick.png
A  ui/public/assets/items/item_caduceus.png
A  ui/public/assets/items/item_helm_of_the_hivemind.png
A  ui/public/assets/items/item_horn_of_battle.png
A  ui/public/assets/items/item_horn_of_battle_greater.png
A  ui/public/assets/items/item_red_ledger.png
A  ui/public/assets/items/item_ristuls_devotion.png
A  ui/public/assets/items/item_skypiercer.png
A  ui/public/assets/items/item_starforge.png
A  ui/public/assets/items/item_stygian_desolator.png
A  ui/public/assets/items/item_vile_phial.png
M  ui/public/assets/manifest.json
M  ui/src/lib/teamfights.ts
```

## 最近提交

```text
6d20b2d (HEAD -> main, origin/main, origin/HEAD) docs: note wrangler direct connection
707fa5a chore(release): publish desktop client with combat killer labels
cfe4e4b feat: show death killer in combat nodes
d2aafd6 docs: note current local proxy ports
b4b43e9 fix: track data/names/heroes.json source file
```

---

更完整的上下文见 `context.md`、`decisions.md` 和 `changelog.md`。
