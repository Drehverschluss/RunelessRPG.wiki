# Relics

Since 0.6.0. Three small relics for the early game, for the trinket slot of Spell Engine. They are meant for every class,
because melee and ranged skills cost mana too.

![Starter jewelry and relics](https://raw.githubusercontent.com/Drehverschluss/RunelessRPG/main/docs/images/starter-jewelry-relics.png)

**Only with [Curios API](https://www.curseforge.com/minecraft/mc-mods/curios).** Without it the items do not exist (the log
says "rings, amulets and relics: off, they need Curios API"). Accessories works too, through its Curios compatibility layer.

- The slot comes from Spell Engine (`spell_trinket`, "Trinket"), RunelessRPG does not add one. Relics only fit there.
- **Loot only**, common rarity, like the tier 1 relics of Relics (RPG Series).
- The effects only work in the slot, never in the hand.
- All values, chances, durations and cooldowns are in
  [`runelessrpg-jewelry-server.toml`](Configuration#jewelry-runelessrpg-jewelry-servertoml).

| Relic | Kind | Effect |
|---|---|---|
| Bound Mana Shard | passive | +6 Max Mana, +0.1 Mana Regeneration per second |
| Echoing Bell | on hit | 10 % chance on a hit to restore 5 mana, then 20 seconds of cooldown |
| Lens of Clarity | use | Clarity for 8 seconds: −25 % Mana Cost. 60 seconds of cooldown, costs no mana |

Fixed values instead of percentages: early on the shard is +30 % Max Mana, with 180 Max Mana it is +3 %. The relics help at
the start and are replaced later on their own.

## Echoing Bell

- **Which hits count:** the same as for [Mana Leech and Spell Mana Leech](Overcharge-and-Leech#what-counts). Melee hits, arrows and
  crossbow bolts, physical skills like Whirlwind, and direct hits of your own spells (projectile, impact, area hit while
  casting, every tick of a channeled spell).
- **Which hits do not count:** clouds and zones (Fire Wall), summons (Fire Hydra), damage over time (poison, burning), thorns,
  explosions, healing, armor stands and everything in `#runelessrpg:no_mana_leech` (training dummies).
- **An area hit rolls once.** A Frost Nova on six targets has one 10 % chance, not six.
- **No roll while your mana is full**, so a proc is never wasted.
- The mana pays back debt first and never goes above max mana. It does not cause Mana Sickness.
- After a proc the bell cools down for 20 seconds. You see it on the bell in the slot, like on an ender pearl. A second bell
  does not help, the cooldown is the same for every bell.
- A soft chime and a few light blue sparks show the proc.

Rough numbers: with one hit per second the next proc comes about 10 seconds after the cooldown, so about 5 mana every 30
seconds or +0.17 mana per second. Early on that is a third more regeneration, later hardly anything.

## Lens of Clarity

![Lens of Clarity tooltip](https://raw.githubusercontent.com/Drehverschluss/RunelessRPG/main/docs/images/tooltip-relic.png)

- **Use it from the spell hotbar of Spell Engine**, like the orbs of Relics. The lens shows up there while you hold a weapon:
  a staff or wand, a melee weapon of the RPG Series, a vanilla sword, axe, trident or mace, a bow or a crossbow. With an empty
  hand, a tool, a shield or a block in your hand Spell Engine shows no active spells at all, so there is no lens either.
- The lens itself **costs no mana** (it is in `#runelessrpg:cost/free`). It gives no Ascendant charge.
- **Clarity** lowers the attribute Mana Cost by 25 points for 8 seconds. The floor of 50 % (30 % with Infinite Spells) still
  applies, and [Overcharge](Overcharge-and-Leech#overcharge) comes after it as always.
- **Spell haste does not shorten the 60 seconds**, the cooldown is the same for every class.
- The cooldown shows in the spell hotbar and on the lens in the slot.

Example, Fireball with base cost 4:

| You have | Mana Cost | Cost |
|---|---|---|
| Clarity | 75 % | 3.0 |
| + Magical Stability (−15) | 60 % | 2.4 |
| + Tranquil Pendant (−6) | 54 % | 2.16 |
| + Azure V on the staff (−20) | 34 % → floor 50 % | 2.0 |
| the same with Infinite Spells | 14 % → floor 30 % | 1.2 |

Milk and `/effect clear` end Clarity like any effect.

## Cannot be taken off while cooling down

The Echoing Bell after a proc and the Lens of Clarity after use stay in their slot until the cooldown is over, like the
relics of Relics (RPG Series). Creative players can take them off. Dying drops them as usual.

## Where to find them

**With Relics (RPG Series)** the relics are in the RPG Series
loot tag `#rpg_series:loot_tier/tier_1_relics`, next to the tier 1 relics of Relics: by default temples, pillager outposts,
small ocean ruins, mansions, the common trial chamber rewards and evokers. Spell Engine keeps a cache of these tags, so new
entries only drop after the second start of the game or server (or after `/reload`).

**Without Relics** RunelessRPG adds one random relic of `#runelessrpg:relics` to these loot tables itself:

| Loot table | Chance |
|---|---|
| `minecraft:chests/desert_pyramid` | 5 % |
| `minecraft:chests/jungle_temple` | 5 % |
| `minecraft:chests/pillager_outpost` | 5 % |
| `minecraft:chests/underwater_ruin_small` | 3 % |
| `minecraft:chests/woodland_mansion` | 4 % |
| `minecraft:chests/trial_chambers/reward_common` | 3 % |

Tables and chances are `relics` in the `[loot]` section of the config, the switch is `relicMode` (`AUTO`, `ALWAYS`, `OFF`).
Why Relics decides: Spell Engine hands out the loot tags even without any RPG Series mod. Alone in them, three relics would be
in every temple.

## For pack developers

- Item tag `#runelessrpg:relics`: what RunelessRPG's own loot rolls from, and what goes into the RPG Series tag.
- The relics are in `#spell_engine:spell_trinket`, which Spell Engine puts into the Curios slot `spell_trinket`.
- The spell of the lens is `runelessrpg:lens_of_clarity` (school arcane, `secondary_archetype: ANY`). A data pack can replace
  the spell file, for example for other particles or sounds. Duration and cooldown always come from the config.
- The effect is `runelessrpg:clarity`; Hudscope and other effect HUDs show it like any effect.
- The mana of the Echoing Bell comes as `ManaChangeEvent` with the reason `RELIC` ([API and events](API-and-Events)).

## With RunelessRPG Mana Bridge

All three relics also work while Iron's Spells 'n Spellbooks or Ars Nouveau leads the mana pool:

- The Bound Mana Shard gives +30 mana of the leading mod (with the default factor of 5).
- Direct hits of Iron's and Ars spells count for the Echoing Bell (the same hits that count for Spell Mana Leech; if the Bridge
  turns spell mana leech off for a mod, its hits do not count for the bell either).
- Clarity also lowers the cost of Iron's and Ars spells. Spells that Ars 'n Spells pays itself keep their cost.
