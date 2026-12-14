# Datapacks and tags

Everything RunelessRPG decides from data can be changed with a datapack. Tags are merged with the bundled ones unless
a file sets `"replace": true`. `/reload` applies changes; clients get the new tags and costs right away.

## Spell tags (cost categories)

Spell tags live in `data/<namespace>/tags/spell/` (Spell Engine's spell registry). See
[Spell costs](Spell-Costs#which-spells-cost-mana) for the order in which they are checked.

| Tag | Category | Bundled content |
|---|---|---|
| `#runelessrpg:cost/spells` | spell | empty (spells with rune costs are found automatically) |
| `#runelessrpg:cost/class_skills` | class skill | Rogues & Warriors, Archers, Archers Expansion, Bards RPG, Berserker RPG, Forcemaster RPG, `lne_archers`, `lne_rogues` |
| `#runelessrpg:cost/weapon_skills` | weapon skill | Spell Engine weapon skills (`rpg_series:cleave`, `fan_of_knives`, `flurry`, `ground_slam`, `impale`, `smash`, `swift_strikes`, `swipe`, `thrust`, `whirlwind`), More RPG Library (`mrpg_lib:burstcrack`, `decapitate`, `puncture`) |
| `#runelessrpg:cost/item_abilities` | item ability | Relics (`relics_rpgs:*`), More Relics (`more_relics:*`) |
| `#runelessrpg:cost/free` | free | empty |

All bundled entries are written with `"required": false`, so missing mods do no harm. Follow-up effects of other spells
(explosions, clouds, helper spells) are deliberately not listed: only what the player casts himself can cost mana.

Example: make Fire Breath a class skill and Heal free.

`data/runelessrpg/tags/spell/cost/class_skills.json`

```json
{
  "values": [ { "id": "wizards:fire_breath", "required": false } ]
}
```

`data/runelessrpg/tags/spell/cost/free.json`

```json
{
  "values": [ "paladins:heal" ]
}
```

A spell that is in two category tags uses the first match (item abilities, weapon skills, class skills, spells).

## Per-spell costs

A datapack can give single spells a **fixed base cost** or a **factor** on their tier cost. Player attributes (Mana
Cost, Overcharge) apply to both.

- Path: `data/<namespace>/runelessrpg/spell_costs/<any name>.json`
- `costs`: spell id → fixed base cost (a number ≥ 0). It replaces the tier table and the category multiplier and
  applies even if the spell's category is switched off.
- `factors`: spell id → factor (a number ≥ 0). Base cost = tier cost × factor × category multiplier. The spell keeps
  its category: the factor follows `tierCosts`, the multiplier and turning the category off.

```json
{
  "costs": {
    "wizards:fireball": 6,
    "archers:power_shot": 0
  },
  "factors": {
    "wizards:frostbolt": 0.7,
    "wizards:arcane_beam": 2
  }
}
```

**Which value wins:**

- **Same path:** if several packs contain a file with the same path, only the one from the highest pack counts (like
  recipes or loot tables). That is how a pack replaces or turns off the built-in file
  `data/runelessrpg/runelessrpg/spell_costs/rpg_series.json`, see
  [Spell costs](Spell-Costs#built-in-costs-for-the-rpg-series).
- **Different files** are merged: first in pack order (vanilla, then the mods, then the world's datapacks, KubeJS and
  similar), inside a pack by file name. For the same spell the later entry wins, fixed cost or factor.
- Inside one file a fixed cost wins over a factor for the same spell.
- Entries for spells that are not installed are skipped without a message, so one file can cover optional mods.
- Invalid entries (negative values, invalid ids) are skipped with a warning in the log.
- A cost of 0 keeps the spell handled by RunelessRPG (no runes) without costing mana.

Example: turn off the built-in factors and give Frostbolt your own fixed cost.

`data/runelessrpg/runelessrpg/spell_costs/rpg_series.json`

```json
{
  "costs": {}
}
```

`data/mypack/runelessrpg/spell_costs/costs.json`

```json
{
  "costs": { "wizards:frostbolt": 4 }
}
```

Other mod authors can ship such a file with their mod to give their spells a mana cost. Use your own file name: a file
with the same path as one from another mod replaces it.

## Item tags

| Tag | Bundled content | Used by |
|---|---|---|
| `#runelessrpg:enchantable/armor` | `#minecraft:enchantable/armor` (optional) | Armor enchantments |
| `#runelessrpg:enchantable/magic_weapon` | `#spell_power:enchantable/haste` (optional) | Spell weapon enchantments (also Resonant), spell weapon affixes (and excluded from the Mana Leech affix) |
| `#runelessrpg:enchantable/weapon` | `#minecraft:swords`, `#minecraft:axes`, `#minecraft:enchantable/mace`, `#minecraft:enchantable/bow`, `#minecraft:enchantable/crossbow`, `#minecraft:enchantable/trident`, **minus** `#runelessrpg:enchantable/magic_weapon` | Mana-Thirsty |
| `#runelessrpg:jewelry/uniques` | The four single uniques (optional) | RPG Series loot tag for tier 3 accessories (with Jewelry), RunelessRPG's own loot, see [Jewelry and sets](Jewelry-and-Sets#where-to-find-them) |
| `#runelessrpg:jewelry/set_pieces` | The four set pieces (optional) | The same for tier 4 accessories |
| `#runelessrpg:jewelry/starter` | Lapis Band, Amethyst Charm (optional, since 0.6.0) | The same for tier 0 accessories |
| `#runelessrpg:relics` | The three relics (optional, since 0.6.0) | RPG Series loot tag for tier 1 relics (with Relics), RunelessRPG's own loot, see [Relics](Relics#where-to-find-them) |

Tags are merged, but NeoForge tags can also take entries out with a `"remove"` list (ids or `#tags`), without
`"replace": true`. `#runelessrpg:enchantable/weapon` uses it to keep spell weapons out, even if a pack puts a staff into
`#minecraft:swords`. Example: no Mana-Thirsty on tridents.

`data/runelessrpg/tags/item/enchantable/weapon.json`

```json
{
  "values": [],
  "remove": [ "#minecraft:enchantable/trident" ]
}
```

## Damage type tags

| Tag | Bundled content | Used by |
|---|---|---|
| `#runelessrpg:mana_leech/weapon_damage` | `minecraft:player_attack`, `minecraft:arrow`, `minecraft:trident` | Damage types that count for Mana Leech (spell damage in `#spell_power:all` never does) |
| `#runelessrpg:mana_orbs/ignored_damage` | `minecraft:thorns` | Damage types that never create [mana orbs](Mana-Orbs) from boss hits |

The damage type `runelessrpg:mana_backlash` (Borrowed Power) is added to `#minecraft:bypasses_armor`,
`#minecraft:bypasses_enchantments` and `#minecraft:bypasses_cooldown`.

## Entity type tags

| Tag | Bundled content | Used by |
|---|---|---|
| `#runelessrpg:no_mana_leech` | `minecraft:armor_stand` | Entities that never give mana through leech; add training dummies here |
| `#runelessrpg:no_mana_orbs` | empty | Mobs that never drop [mana orbs](Mana-Orbs), not even with a data file entry |
| `#runelessrpg:mana_orb_bosses` | `#c:bosses` (optional entry) | Bosses: no kill chance, orbs from hits instead (see [Mana Orbs](Mana-Orbs#bosses)) |

Example: bosses of a mod that are not in `#c:bosses`, in
`data/runelessrpg/tags/entity_type/mana_orb_bosses.json` of a datapack (tags are merged, `"required": false` keeps the
file working when the mod is missing):

```json
{
  "values": [
    { "id": "remnant_bosses:hollow_sovereign", "required": false },
    { "id": "alexsmobs:void_worm", "required": false }
  ]
}
```

## Mana orb values per mob

Files `data/<namespace>/runelessrpg/mana_orbs/*.json` set a chance `factor`, an orb `count` and an optional
`baseChance` per entity id or entity tag. Format, precedence and examples: [Mana Orbs](Mana-Orbs#per-mob-values).

## Enchantment tags

The seven mana enchantments are in `#minecraft:non_treasure`, the two leech enchantments (Mana-Thirsty, Resonant)
only in `#minecraft:on_random_loot`, see [[Enchantments]].

## Other data

| Path | Content |
|---|---|
| `data/runelessrpg/enchantment/*.json` | The nine enchantments (vanilla format) |
| `data/runelessrpg/runelessrpg/spell_costs/rpg_series.json` | Built-in cost factors for the RPG Series, see [Spell costs](Spell-Costs#built-in-costs-for-the-rpg-series) |
| `data/runelessrpg/loot_modifiers/remove_disabled_enchantments.json` | Global loot modifier that removes turned-off leech enchantments from new loot |
| `data/runelessrpg/affixes/**/*.json` | The six Apotheosis affixes, only loaded with Apotheosis, see [Apotheosis affixes](Apotheosis-Affixes) |
| `data/runelessrpg/damage_type/mana_backlash.json` | Damage type of the Borrowed Power backlash |

## Cost report

`config/runelessrpg/spell_costs_report.json` lists every spell of the spell registry with its resolved category and
base cost. It is written when the server starts, after every `/reload` and with `/runelessrpg report`.

```json
{
  "note": "Base costs without player attributes (mana_cost, overcharge). calculation = tier cost × factor × category multiplier, or a fixed value. Generated by RunelessRPG.",
  "spells": [
    {
      "id": "wizards:arcane_beam",
      "mod": "wizards",
      "type": "ACTIVE",
      "category": "SPELL",
      "source": "BUILTIN",
      "tier": 3,
      "cast": "CHANNEL",
      "channelTicks": 25,
      "baseCost": 20.0,
      "tierCost": 10.0,
      "factor": 2.0,
      "multiplier": 1.0,
      "calculation": "10 × 2 = 20",
      "baseCostPerTick": 0.8
    }
  ]
}
```

| Field | Meaning |
|---|---|
| `type` | `ACTIVE` or `PASSIVE` |
| `category` | `NONE`, `FREE`, `SPELL`, `CLASS_SKILL`, `WEAPON_SKILL`, `ITEM_ABILITY` |
| `source` | Where the decision came from: `TAG`, `RUNE` (rune cost item), `DATAPACK` (fixed cost or factor from a datapack), `BUILTIN` (fixed cost or factor from RunelessRPG's own data), `FREE`, `NONE` |
| `cast` | `INSTANT`, `CASTING`, `CHANNEL`, `CHARGED`, or `PASSIVE` |
| `channelTicks` | Number of channel ticks (0 for other spells) |
| `baseCost` | Base cost before player attributes |
| `tierCost`, `factor`, `multiplier` | Only for spells that cost mana and have no fixed cost: the parts of the base cost |
| `calculation` | Only for spells that cost mana: the calculation as text, e.g. `5 × 0.7 = 3.5`, or the fixed value |
| `baseCostPerTick` | Only for channeled spells: base cost per channel tick |
