# Pack integration

RunelessRPG's six attributes are normal attributes. Anything that can put attribute modifiers on gear can give mana:
equipment configs of other mods, Apotheosis, KubeJS, datapack enchantments, loot functions.

## Mana on RPG Series gear

The RPG Series class mods read their weapon and armor stats from config files: `config/wizards/equipment_v2.json`,
`config/paladins/equipment_v2.json`, `config/rogues/equipment_v3.json` and `config/archers/equipment.json` (with
`ranged_weapons` and `melee_weapons` instead of `weapons`). Every armor piece and weapon has a list `attributes`, and
any attribute id works there, including RunelessRPG's:

```json
{
  "armor_sets": {
    "wizard_robe": {
      "head": {
        "armor": 1,
        "attributes": [
          { "attribute": "spell_power:arcane", "value": 0.2, "operation": "ADD_MULTIPLIED_BASE" },
          { "attribute": "runelessrpg:max_mana", "value": 5.0, "operation": "ADD_VALUE" },
          { "attribute": "runelessrpg:mana_regen", "value": 0.1, "operation": "ADD_VALUE" }
        ]
      }
    }
  },
  "weapons": {
    "staff_wizard": {
      "attack_damage": 4.0,
      "attack_speed": -3.0,
      "attributes": [
        { "attribute": "runelessrpg:mana_cost", "value": -0.05, "operation": "ADD_VALUE" }
      ]
    }
  }
}
```

Only the changed entries are shown; keep everything else of the file. The percentage attributes take fractions
(`-0.05` = −5 % Mana Cost).

## Dungeon Difficulty

Dungeon Difficulty scales the attributes of looted gear by the difficulty level of the place where it is found. It
only scales the attributes listed in `loot_scaling` (`config/dungeon_difficulty_v2.json`). To make mana on armor grow
with the level, add RunelessRPG's attributes there:

```json
{
  "loot_scaling": {
    "armor": [
      {
        "item_matches": { "id": "*" },
        "attributes": [
          { "attribute": "runelessrpg:max_mana", "operation": "MULTIPLY_BASE", "value": 0.1 },
          { "attribute": "runelessrpg:mana_regen", "operation": "MULTIPLY_BASE", "value": 0.1 }
        ]
      }
    ],
    "weapons": [
      {
        "item_matches": { "id": "*" },
        "attributes": [
          { "attribute": "runelessrpg:max_mana", "operation": "MULTIPLY_BASE", "value": 0.1 }
        ]
      }
    ]
  }
}
```

Add these entries to the existing `armor` and `weapons` lists of your config. `MULTIPLY_BASE` raises the item's own
`add_value` modifiers of that attribute by `value` × level (10 % per level here), so only gear that already has mana
gets more; `ADDITION` adds `value` × level to every matching item. The format was checked against Dungeon
Difficulty's 1.21.1 source (`Config.java`, `ItemScaling.java`).

Mana Cost is a percentage that is better when lower; scaling it with `MULTIPLY_BASE` makes a −10 % item −15 % at
level 5, so the floor `minManaCostPercent` matters more with it.

## Attribute icons

RunelessRPG ships an icon for each of its attributes in `assets/runelessrpg/textures/attribute_icon/<attribute>.png`
(32×32). Mods that look for attribute icons in that place show them, for example
[Gearscope](https://github.com/Drehverschluss/Gearscope).

Apothic Attributes does not read this folder. To show icons in its attribute tooltips, a resource pack can add a font
with the icons as characters (a `bitmap` provider in `assets/<namespace>/font/…`) and put those characters in front of
the attribute names in the language file (`attribute.name.runelessrpg.max_mana` and so on). This is a resource pack
change only; RunelessRPG does not need to know about it.

## Making spells free or more expensive

| Goal | How |
|---|---|
| One spell free | Add it to `#runelessrpg:cost/free` |
| One spell with its own cost | A [per-spell cost](Datapacks-and-Tags#per-spell-costs) in a datapack |
| Move a skill to another category | Add it to that category tag (checked before the others, see [Spell costs](Spell-Costs)) |
| A whole category back to runes | `spellsEnabled = false` (and so on) in the server config |
| All costs higher or lower | The multipliers or `tierCosts` in the server config |
| Costs depending on the situation | [ManaCostEvent](API-and-Events) from a mod or KubeJS |

## Balancing tips

- **Base pool**: 20 mana covers five tier-0 spells (4 each) or two tier-3 spells (10 each). With 0.5 mana per second a
  tier-0 spell comes back in 8 seconds. Raise `baseMaxMana` and `baseManaRegen` if casters run dry too quickly at the
  start, or give starter gear some mana.
- **Gear first**: the bundled enchantments and affixes give fixed amounts (Manafused V is +15 per armor piece). A full
  set with enchantments and affixes can reach well over 100 max mana; balance spell costs against that, not against
  the base pool.
- **Mana Cost floor**: reductions from enchantments, affixes, Magical Stability and Spell Infinity add up quickly. The
  floor (`minManaCostPercent`, 50 %) keeps spells from becoming free; lower it with care.
- **Leech**: keep Spell Mana Leech lower than Mana Leech; spells hit harder and more often. The bundled affixes use
  about half.
- **Class skills and weapon skills** cost less (×0.75 and ×0.5) because they are used often and next to normal
  attacks.
- **Channeled spells** cost the same total as other spells of their tier, spread over the channel.
- Use `/runelessrpg report` to get an overview of all costs and `/runelessrpg cost <spell> <player>` to check a single
  player.
