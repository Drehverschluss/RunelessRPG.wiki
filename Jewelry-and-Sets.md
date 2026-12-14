# Jewelry and sets

Since 0.5.0. Four unique rings and amulets with mana values, and two sets of a ring and an amulet with a set bonus. Since
0.6.0 also two craftable [starter pieces](#starter-jewelry) for the early game. The relics for the trinket slot have their
own page: [Relics](Relics).

![Rings and amulets](https://raw.githubusercontent.com/Drehverschluss/RunelessRPG/main/docs/images/jewelry.png)

**Only with [Curios API](https://www.curseforge.com/minecraft/mc-mods/curios).** Without it the items do not exist, and
RunelessRPG is the same as before (the log says "rings and amulets: off, they need Curios API"). Accessories works too,
through its Curios compatibility layer.

- RunelessRPG gives the player one ring and one necklace slot. More slots from other mods or datapacks work.
- The uniques and set pieces are **loot only**, there are no recipes and no trades. They are fireproof.
- Every unique can be worn **only once**, also with several ring slots. Different pieces can be worn together. The starter
  jewelry is not unique.
- The values count in the slot, never in the hand.
- All values are in [`runelessrpg-jewelry-server.toml`](Configuration#jewelry-runelessrpg-jewelry-servertoml).

## Starter jewelry

Since 0.6.0. Two simple pieces you can craft early. Fixed values: they help a lot at the start and are replaced later by
better jewelry on their own.

| Item | Slot | Value | Recipe |
|---|---|---|---|
| Lapis Band | ring | +4 Max Mana | 3 copper ingots and 1 lapis lazuli |
| Amethyst Charm | necklace | +0.15 Mana Regeneration per second | string, copper ingot, amethyst shard |

```
Lapis Band          Amethyst Charm
 .  L  .             .  S  .
 C  .  C             .  C  .
 .  C  .             .  A  .
L = lapis lazuli, C = copper ingot, S = string, A = amethyst shard
```

- The shapes are the same as the gem rings and necklaces of Jewelry (RPG Series). The recipes unlock in the recipe book when
  you pick up lapis lazuli or an amethyst shard.
- **Not unique:** two Lapis Bands in two ring slots give +8 Max Mana. With two ring slots and one necklace slot you start with
  28 instead of 20 Max Mana and 0.65 instead of 0.5 mana per second.
- Common rarity, not fireproof, like the copper ring of Jewelry. They are also loot (see [below](#where-to-find-them)).

## Single uniques

Three values each, no effects.

| Item | Slot | Values |
|---|---|---|
| Wellspring Band | ring | **+20 % Max Mana**, +8 Max Mana, +0.2 Mana Regeneration per second |
| Tranquil Pendant | necklace | +12 Max Mana, +10 % Mana Regeneration, −6 % Mana Cost |
| Hungering Band | ring | +2 % Mana Leech, +5 % Attack Speed, +8 Max Mana |
| Arcane Echo | necklace | +1.5 % Spell Mana Leech, +8 % Spell Power (all schools), +3 % Spell Critical Chance |

- The 20 % of the Wellspring Band count on the base value plus **all flat bonuses** (gear, enchantments, affixes). Several
  percent bonuses add up. With 100 max mana the ring gives (100 + 8) × 1.2 = 129.6.
- With Ranged Weapon API, the attack speed of the Hungering Band also counts as draw speed for bows and crossbows.

## Sets

Two values per piece. The set bonus needs **both** pieces.

| Set | Ring | Amulet |
|---|---|---|
| **Ascendant** (spellcasters) | Ascendant Signet: +10 % Overcharge, +4 % Spell Haste | Ascendant Amulet: +15 Max Mana, +10 % Spell Critical Damage |
| **Bloodprice** (melee and ranged) | Bloodprice Ring: +6 % Attack Damage, +1.5 % Mana Leech | Bloodprice Talisman: +4 Max Health, +10 Max Mana |

With Ranged Weapon API, the attack damage of the Bloodprice Ring also counts as ranged damage.

The tooltip of a set piece shows both pieces with a check mark for what you wear. The bonus is gray until it is active.

![Set tooltip](https://raw.githubusercontent.com/Drehverschluss/RunelessRPG/main/docs/images/tooltip-jewelry-set.png)

**Only one set bonus is active at a time.** If you wear both sets (a pack with two necklace slots), the set that was
complete first counts, also after logging out. Take one of its pieces off and the other set takes over.

### Ascendant

- Every spell or skill you cast adds **one charge, up to 5**. Each charge gives **+8 % Overcharge**, so 5 charges give
  +40 %: +20 % damage and healing for +40 % mana cost (see [Overcharge](Overcharge-and-Leech#overcharge)).
- Only casts that cost mana count. Passive spells and triggers do not.
- A channeled spell counts once, with its first tick. While you keep channeling, the charges stay.
- **4 seconds** after your last cast or channel tick, all charges are gone.
- The charges are the level of the effect *Ascendance*, with the number on its icon. Taking off a set piece, dying,
  logging out and milk end them.
- A cast is paid with the charges you had when you cast it, its own charge comes afterwards.

Overcharge costs more mana than it adds damage. The set is for short fights and for gear with plenty of mana; if you run
dry anyway, it lowers your damage over a long fight.

### Bloodprice

- If your mana does not cover a cost, you pay the rest with **health: 1 health per 2 mana**. This works for spells, class
  and weapon skills and every tick of a channeled spell.
- It **stops at 30 %** of your max health. Bloodprice itself never kills you. With 20 health you can pay up to 28 mana.
- The health is taken directly, not as damage: armor, Resistance and absorption hearts do not matter, there is no
  knockback, no invulnerability time, and "when hurt" effects do not trigger.
- Order: **mana → health → debt** ([Borrowed Power](Potions#borrowed-power) or a debt mode) → the cast fails as usual. If all
  of it together is not enough, you lose nothing.
- It does not pay back a debt you already have.
- **Careful with Borrowed Power:** if you go down to 30 % health and then into debt, the backlash of the potion can kill you.
- Creative players never pay with health.

## Where to find them

**With [Jewelry (RPG Series)](https://www.curseforge.com/minecraft/mc-mods/jewelry)** the items are in the RPG Series loot
tags, next to the jewelry of the same tier:

| Items | Loot tag |
|---|---|
| Starter jewelry | `#rpg_series:loot_tier/tier_0_accessories` |
| Single uniques | `#rpg_series:loot_tier/tier_3_accessories` |
| Set pieces | `#rpg_series:loot_tier/tier_4_accessories` |

With the default loot config of the RPG Series that means, for example, mineshafts, igloos and shipwreck supply chests for
the starter jewelry, bastions and the Wither for the single uniques, and
end cities, the unique trial chamber rewards and the Warden for the set pieces. Spell Engine keeps a cache of these tags,
so new entries only drop after the second start of the game or server (or after `/reload`).

**Without Jewelry** RunelessRPG adds them to these loot tables itself:

| Loot table | Single unique | Set piece |
|---|---|---|
| `minecraft:chests/bastion_treasure` | 10 % | – |
| `minecraft:chests/stronghold_library` | 5 % | – |
| `minecraft:chests/woodland_mansion` | 4 % | – |
| `minecraft:chests/ancient_city` | 4 % | 1 % |
| `minecraft:chests/trial_chambers/reward_ominous` | 4 % | 2 % |
| `minecraft:chests/end_city_treasure` | – | 4 % |

The starter jewelry (one random piece of `#runelessrpg:jewelry/starter`):

| Loot table | Chance |
|---|---|
| `minecraft:chests/simple_dungeon` | 5 % |
| `minecraft:chests/abandoned_mineshaft` | 4 % |
| `minecraft:chests/shipwreck_supply` | 4 % |
| `minecraft:chests/igloo_chest` | 10 % |

Tables, chances and the mode (`AUTO`, `ALWAYS`, `OFF`) are in the `[loot]` section of the config. Why Jewelry decides:
Spell Engine hands out the loot tags even without any RPG Series mod. Alone in them, these items would be in every
chest.

## For pack developers

- Item tags `#runelessrpg:jewelry/uniques`, `#runelessrpg:jewelry/set_pieces` and `#runelessrpg:jewelry/starter`: what
  RunelessRPG's own loot rolls from, and what the RPG Series loot tags contain.
- The recipes have the ids `runelessrpg:lapis_band` and `runelessrpg:amethyst_charm`. A data pack can replace them or turn
  them off like any recipe.
- To keep the items out of the RPG Series loot, take them out with a `"remove"` list, for example in
  `data/rpg_series/tags/item/loot_tier/tier_3_accessories.json`:

  ```json
  {
    "values": [],
    "remove": [ "#runelessrpg:jewelry/uniques" ]
  }
  ```
- Both set bonuses can be changed or turned off in the config. Changes apply to worn items right away.
- The creative inventory has the items in the combat tab.

## With RunelessRPG Mana Bridge

The values (also of the starter jewelry) and both set bonuses also work while Iron's Spells 'n Spellbooks or Ars Nouveau
leads the mana pool, and for
their spells:

- The 20 % of the Wellspring Band count on the leading mod's max mana with its flat bonuses.
- Iron's and Ars spells add Ascendant charges; a continuous Iron's spell counts once. Ars' Reactive enchantment counts like a
  normal cast, because it pays the same way.
- Bloodprice pays for Iron's and Ars spells too.
- Spells that Ars 'n Spells pays itself use neither set bonus.
