# Overcharge and leech

## Overcharge

`runelessrpg:overcharge` makes spells **cost more and hit harder**. It is its own attribute, so cost reduction and the
damage bonus never cancel each other out.

- **Cost**: +Overcharge on top of everything else, after the floor of Mana Cost (see [Spell costs](Spell-Costs)).
- **Damage and healing**: × (1 + Overcharge × `overchargeDamageFactor`). With the default factor 0.5, +20 % cost gives
  +10 % damage.
- **Healing** gets the bonus too while `overchargeAffectsHealing = true` (default).
- Only spells that cost the casting player mana get the bonus. Spells that are free, not handled, or cast by mobs get
  nothing.

| Overcharge | Cost | Damage / healing (factor 0.5) |
|---|---|---|
| +10 % | ×1.10 | +5 % |
| +25 % | ×1.25 | +12.5 % |
| +50 % | ×1.50 | +25 % |

The spell tooltip shows the bonus below the cost ("Overcharge: +12.5% damage").

Sources: the enchantment Inspired, the Apotheosis affix, the Ascendant Signet and the charges of the
[Ascendant set](Jewelry-and-Sets#ascendant).

### Summons, clouds and placed entities

Summons (Fire Hydra, Frost Elemental, Spirit Wolf …), lasting spell clouds and zones (Fire Wall, Bear Trap, banners
…) and entities a spell places with its spawn action keep the bonus they were **paid with**: the Overcharge of the caster at the
moment they were created is stored on the entity and used for its whole lifetime. Switching weapons afterwards changes
nothing. Projectiles these entities launch, and projectiles split from other projectiles, use the same stored value.

With `overchargeAffectsSummons = false` they get no bonus at all.

## Mana Leech

`runelessrpg:mana_leech`: a part of the **weapon damage** you deal comes back as mana.

```
mana = damage dealt × Mana Leech × share
```

- **Weapon damage** is damage whose type is in `#runelessrpg:mana_leech/weapon_damage` (default: `player_attack`,
  `arrow`, `trident`) and not a spell damage type (`#spell_power:all`). Thorns, fire, explosions and similar damage
  never count.
- Physical skills (Whirlwind, Power Shot …) count when they deal one of these damage types.
- **Limit per second:** weapon leech gives at most `manaLeechMaxPerSecond` mana per second (default **2.5**, 0 = no
  limit). It counts all sources of the attribute together (affixes, Mana-Thirsty, gear). Up to one second of it is
  stored, so a single big hit after a pause still gives up to 2.5; in a long fight the result is at most 2.5 per
  second. It is counted in game ticks (20 per second, so `/tick rate` changes it like regeneration and cooldowns) and
  applied last, after the share for further targets and the overkill limit. Reason: weapon damage grows a lot late in
  the game; without a limit, a few percent of leech cover the mana of every skill several times over.

## Spell Mana Leech

`runelessrpg:spell_mana_leech`: a part of the damage of your **direct spell hits** comes back as mana. It uses its own
attribute because spell damage is usually much higher than weapon damage; give it lower values on gear.

- Counts only magic damage (`#spell_power:all`) of an **active** spell the player cast himself, hitting directly.
- Each tick of a channeled spell is a direct hit.
- No limit per second: in my measurements 3 % Spell Mana Leech covered only 7–68 % of what a wizard was missing late
  in the game.

## What counts

| Hit | Mana Leech | Spell Mana Leech |
|---|---|---|
| Melee attack, arrow, trident | ✔ | – |
| Physical skill (weapon damage type) cast by the player | ✔ | – |
| Spell projectile, impact, instant or area hit while casting | – | ✔ |
| Channel tick (Arcane Beam, Blizzard …) | – | ✔ |
| Stashed spell released by a trigger | ✔ (weapon damage only) | – |
| Lasting cloud or zone (Fire Wall, Bear Trap, banners …) | – | – |
| Summon and its projectiles (Fire Hydra …) | – | – |
| Entity placed by a spell's spawn action, and its projectiles | – | – |
| Damage over time, status effects | – | – |
| Thorns, fire, explosions | – | – |
| Healing | – | – |

### Rules for both

- **Several targets**: the first target hit in a game tick gives the full amount; every further target in the same tick
  gives only `manaLeechExtraTargetPercent` / `spellManaLeechExtraTargetPercent` (default 25 %). With 0 only the first
  target counts. Weapon and spell leech count separately.
- **No mana from overkill**: with `leechCapAtTargetHealth = true` (default) at most the health plus absorption the
  target had before the hit counts.
- **Absorption** hearts the hit removes count as damage.
- **No leech** from targets in `#runelessrpg:no_mana_leech` (default: armor stands; add training dummies there), and
  never from hitting yourself.
- Leech never fills above max mana and pays debt back first.

## Sources

- The loot-only enchantments [Mana-Thirsty and Resonant](Enchantments#leech-enchantments-loot-only)
  (+1.5 / 2.5 / 3.5 % Mana Leech, +1 / 2 / 3 % Spell Mana Leech).
- With Apotheosis, the [affixes](Apotheosis-Affixes) on weapons and spell weapons.
- With Curios API, the rings Hungering Band and Bloodprice Ring (Mana Leech) and the amulet Arcane Echo (Spell Mana Leech), see
  [Jewelry and sets](Jewelry-and-Sets).
- Gear of other mods or of the pack (normal attribute modifiers, see [Pack integration](Pack-Integration)).

All sources add up.

Since 0.6.0 the relic [Echoing Bell](Relics#echoing-bell) uses exactly the hits of the table above (both columns): a counted
hit has a chance to restore a fixed amount of mana, even with 0 % leech.
