# Enchantments

RunelessRPG adds nine enchantments: seven mana enchantments for armor and spell weapons, and two leech enchantments
for weapons that only come from loot.

## Mana enchantments

The seven mana enchantments use fixed values instead of percentages, because +10 % of 20 base mana would be only +2.

| Enchantment | Id | Items | Per level | Level V | Weight |
|---|---|---|---|---|---|
| Manafused | `runelessrpg:manafused` | Armor | +3 Max Mana | +15 per piece | 5 |
| Lucid | `runelessrpg:lucid` | Armor | +0.1 Mana Regeneration/s | +0.5/s per piece | 5 |
| Mana-Stabilized | `runelessrpg:mana_stabilized` | Armor | −2 % Mana Cost | −10 % per piece | 2 |
| Cerulean | `runelessrpg:cerulean` | Spell weapon | +6 Max Mana | +30 | 5 |
| Resplendent | `runelessrpg:resplendent` | Spell weapon | +0.2 Mana Regeneration/s | +1/s | 5 |
| Azure | `runelessrpg:azure` | Spell weapon | −4 % Mana Cost | −20 % | 2 |
| Inspired | `runelessrpg:inspired` | Spell weapon | +5 % Overcharge | +25 % (+12.5 % damage) | 2 |

- All have a maximum level of **V** and are attribute modifiers (`add_value`), active in the armor slots or the main
  hand.
- With **Apothic Enchanting** installed, its `config/apotheosis/enchantments.cfg` raises the maximum level like for
  every other enchantment: IX for Manafused, Lucid, Cerulean and Resplendent, XI for Mana-Stabilized, Azure and
  Inspired (the values per level stay the same, e.g. Lucid IX = +0.9/s per piece). Loot still stops at V
  (`Max Loot Level`); the higher levels need a strong enchanting table. Set `Max Level` or `Forced Level Cap` there to
  limit them.
- Enchanting cost: the weight 5 enchantments use 1 + 11 per level (min) to 12 + 11 per level (max) and an anvil cost
  of 2; the weight 2 enchantments use 5 + 6 per level to 11 + 6 per level and an anvil cost of 4.
- They do not exclude each other or other enchantments.
- Mana Cost reductions from enchantments, affixes and potions add up, but the floor of Mana Cost
  (`minManaCostPercent`, 50 %) still applies, see [Spell costs](Spell-Costs).

## Leech enchantments (loot only)

Two enchantments give [Mana Leech and Spell Mana Leech](Overcharge-and-Leech), so packs without Apotheosis have a
source for both.

| Enchantment | Id | Items | Level I / II / III |
|---|---|---|---|
| Mana-Thirsty | `runelessrpg:mana_leech` | Melee and ranged weapons (`#runelessrpg:enchantable/weapon`) | +1.5 / 2.5 / 3.5 % Mana Leech |
| Resonant | `runelessrpg:spell_mana_leech` | Spell weapons (`#runelessrpg:enchantable/magic_weapon`) | +1 / 2 / 3 % Spell Mana Leech |

- Maximum level **III**, weight 2, anvil cost 4, main hand. The enchantment costs (5 / 15 / 25 to 35 / 45 / 55) let
  loot of strength 1–30 roll all three levels.
- **Only from loot:** enchanted weapons and books in chests (vanilla chests and the RPG Series loot), boss drops and
  treasure from fishing (always level III, like Mending). Never from the enchanting table, librarians, traded
  equipment or mob equipment: skeleton bows and zombie swords would be a farmable source.
- Mana-Thirsty is for swords, axes, maces, bows, crossbows and tridents, but never for spell weapons, even if a pack
  puts a staff into `#minecraft:swords`. Resonant is only for spell weapons.
- They are attribute modifiers on `runelessrpg:mana_leech` and `runelessrpg:spell_mana_leech`, so the tooltip and
  Gearscope show them, and every leech rule applies: less for further targets, nothing from overkill, summons, clouds or
  damage over time. Weapon leech is limited per second (`manaLeechMaxPerSecond`, default 2.5).
- They stack with the Apotheosis affixes as a simple sum.
- The enchantment and the attribute share the same id in different registries; there is no conflict.
- With **Apothic Enchanting**, set `Max Level=3` (or `Forced Level Cap=3`) for both in
  `config/apotheosis/enchantments.cfg`; otherwise two level III books make level IV on the anvil. The entries appear
  after the first start with RunelessRPG.

### Turning them off

Server config `[mana_leech]`:

| Option | Default | Effect |
|---|---|---|
| `manaLeechEnchantmentEnabled` | true | `false`: Mana-Thirsty has no effect |
| `spellManaLeechEnchantmentEnabled` | true | `false`: Resonant has no effect |

- "Off" also works on items that already have the enchantment: it gives no attribute and no mana. The enchantment stays
  stored on the item (its name is still in the tooltip) and works again when turned back on.
- A global loot modifier removes it from newly generated loot. An enchanted book that would end up empty gets another
  random enchantment from `#minecraft:on_random_loot`.
- Changes apply right after the config is reloaded (equipped items are refreshed within 1–2 seconds).

## Which items

| Item tag | Contains (default) | Used by |
|---|---|---|
| `#runelessrpg:enchantable/armor` | `#minecraft:enchantable/armor` | Manafused, Lucid, Mana-Stabilized |
| `#runelessrpg:enchantable/magic_weapon` | `#spell_power:enchantable/haste` (staffs, wands and other spell weapons of Spell Power / the RPG Series) | Cerulean, Resplendent, Azure, Inspired, Resonant |
| `#runelessrpg:enchantable/weapon` | `#minecraft:swords`, `#minecraft:axes`, `#minecraft:enchantable/mace`, `#minecraft:enchantable/bow`, `#minecraft:enchantable/crossbow`, `#minecraft:enchantable/trident`, minus `#runelessrpg:enchantable/magic_weapon` | Mana-Thirsty |

All entries are optional. A pack adds items by adding entries to these tags in a datapack, and takes items out with a
`"remove"` list, see [Datapacks and tags](Datapacks-and-Tags#item-tags).

## Where they come from

The seven mana enchantments are in the vanilla tag `#minecraft:non_treasure`. Vanilla passes this tag on to the
enchanting table, random loot (enchanted books and items in chests), librarian trades, traded equipment and mob
equipment. So they can be found **at the enchanting table, in chest loot, from villagers and on mob gear**.

The two leech enchantments are only in `#minecraft:on_random_loot`, not in `#minecraft:non_treasure` and not in
`#minecraft:treasure` (Apothic Enchanting's table offers `treasure` enchantments once the shelves allow treasure).

### Restricting them in a pack

- **Fewer items**: change the item tags above in a datapack; `"remove"` takes items or whole tags out.
- **Fewer sources**: NeoForge tags can take entries out with a `"remove"` list, so a datapack does not need to replace
  a whole tag. Example: the mana enchantments only at the enchanting table and in loot, not from villagers or on mob
  gear.

  `data/minecraft/tags/enchantment/tradeable.json`, `on_traded_equipment.json` and `on_mob_spawn_equipment.json`:

  ```json
  {
    "values": [],
    "remove": [
      "runelessrpg:manafused", "runelessrpg:lucid", "runelessrpg:mana_stabilized", "runelessrpg:cerulean",
      "runelessrpg:resplendent", "runelessrpg:azure", "runelessrpg:inspired"
    ]
  }
  ```

  The tags that `#minecraft:non_treasure` feeds are `#minecraft:in_enchanting_table`, `#minecraft:on_random_loot`,
  `#minecraft:tradeable`, `#minecraft:on_traded_equipment` and `#minecraft:on_mob_spawn_equipment`.
- **Leech enchantments off**: use the two config options above (also stops them on existing items).
- **Other values**: override `data/runelessrpg/enchantment/<id>.json` in a datapack (same format as vanilla
  enchantments). The leech values are `minecraft:linear` amounts (`base` 0.015, `per_level_above_first` 0.01 for
  Mana-Thirsty).
- Mods that limit enchantments by category treat them like any other data-driven enchantment.

## Spell Infinity

Spell Engine's own enchantment Spell Infinity gets a mana effect from RunelessRPG, see
[Spell costs → Spell Infinity](Spell-Costs#spell-infinity).
