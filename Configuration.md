# Configuration

RunelessRPG has three config files, and a fourth one with Curios API, in the `config` folder:

| File | Side | Content |
|---|---|---|
| `runelessrpg-server.toml` | server (sent to clients) | Mana values, casting rules, costs, channeled spells, overcharge, leech, Spell Infinity, potions |
| `runelessrpg-jewelry-server.toml` | server (sent to clients), only with Curios API | Rings, amulets, set bonuses and their loot |
| `runelessrpg-common.toml` | client and server | Brewing ingredients |
| `runelessrpg-client.toml` | client only | Mana display and mana number, effect of full mana orbs |

- The **server configs** are read by the server and sent to every client when it logs in and again whenever the file
  changes, so tooltips and the cast check on the client always use the server's values. Changes apply while the game
  runs; base values are applied to all online players right away.
- The **common config** is read on both sides when the brewing recipes are built; changes need a restart of server and
  clients, and both should have the same values.
- The **client config** applies as soon as the file is saved. Most of it can be changed with the layout editor (see
  [Mana HUD](Mana-HUD)); *Mods → RunelessRPG → Config → Edit Config Values...* opens NeoForge's config screen for the
  options in game.

Every option has a comment and a valid range in the file.

## Server: `runelessrpg-server.toml`

### `[mana]`

| Option | Default | Range | Meaning |
|---|---|---|---|
| `baseMaxMana` | 20.0 | 0 – 100000 | Base value of `runelessrpg:max_mana` for every player |
| `baseManaRegen` | 0.5 | −1000 – 1000 | Base value of `runelessrpg:mana_regen` (mana per second) |

### `[casting]`

| Option | Default | Range | Meaning |
|---|---|---|---|
| `manaMode` | `FULL_COST` | `FULL_COST`, `DEBT`, `DEBT_LIMIT` | What happens when the mana is too low, see [Spell costs](Spell-Costs#not-enough-mana) |
| `maxDebtPercent` | 50.0 | 0 – 10000 | `DEBT_LIMIT`: lowest mana after a cast, in percent of that spell's cost |
| `creativeFreeCasting` | true | | Creative players cast for free and are never blocked |
| `minManaCostPercent` | 50.0 | 0 – 1000 | Floor of the `runelessrpg:mana_cost` attribute in cost calculations |

### `[costs]`

| Option | Default | Range | Meaning |
|---|---|---|---|
| `tierCosts` | `[4, 5, 7, 10, 14, 18]` | numbers ≥ 0 | Base cost per spell tier (index = tier); higher tiers use the last value, negative tiers the first |
| `spellsEnabled` | true | | Spells that cost runes, plus `#runelessrpg:cost/spells` |
| `spellsMultiplier` | 1.0 | 0 – 1000 | Multiplier for the tier cost of spells |
| `classSkillsEnabled` | true | | Class skills in `#runelessrpg:cost/class_skills` |
| `classSkillsMultiplier` | 0.75 | 0 – 1000 | Multiplier for class skills |
| `weaponSkillsEnabled` | true | | Weapon skills in `#runelessrpg:cost/weapon_skills` |
| `weaponSkillsMultiplier` | 0.5 | 0 – 1000 | Multiplier for weapon skills |
| `itemAbilitiesEnabled` | false | | Item abilities in `#runelessrpg:cost/item_abilities` |
| `itemAbilitiesMultiplier` | 1.0 | 0 – 1000 | Multiplier for item abilities |

A disabled category is left to Spell Engine (runes again); see [Spell costs](Spell-Costs).

### `[channel]`

| Option | Default | Range | Meaning |
|---|---|---|---|
| `channelCostMode` | `DRAIN` | `DRAIN`, `START`, `END` | How channeled spells are paid, see [Spell costs](Spell-Costs#channeled-spells) |
| `channelStartPercent` | 0.0 | 0 – 100 | `DRAIN`: share of the total cost paid when the channel starts |
| `cooldownOnChannelAbort` | true | | An interrupted channel (item switch, new spell, death, logout) gets the cooldown of releasing it at that point |

### `[overcharge]`

| Option | Default | Range | Meaning |
|---|---|---|---|
| `overchargeDamageFactor` | 0.5 | 0 – 10 | Damage / healing bonus = overcharge × this factor |
| `overchargeAffectsHealing` | true | | Overcharge also increases spell healing |
| `overchargeAffectsSummons` | true | | Summons, spell clouds and spell-placed entities keep the bonus they were paid with |

### `[mana_leech]`

| Option | Default | Range | Meaning |
|---|---|---|---|
| `manaLeechExtraTargetPercent` | 25.0 | 0 – 100 | Weapon leech: share for every further target in the same tick (0 = first target only) |
| `manaLeechMaxPerSecond` | 2.5 | 0 – 100000 | Weapon leech: at most this much mana per second from all sources together, up to one second stored for a single hit (0 = no limit). Spell leech has no limit |
| `spellManaLeechExtraTargetPercent` | 25.0 | 0 – 100 | Spell leech: share for every further target in the same tick |
| `leechCapAtTargetHealth` | true | | Count at most the target's health + absorption before the hit (no mana from overkill) |
| `manaLeechEnchantmentEnabled` | true | | Mana-Thirsty works; `false` = no effect, also on existing items, and removed from new loot |
| `spellManaLeechEnchantmentEnabled` | true | | The same for Resonant |

### `[spell_infinity]`

| Option | Default | Range | Meaning |
|---|---|---|---|
| `mode` | `REDUCE_COST` | `REDUCE_COST`, `NONE` | Effect of `spell_engine:spell_infinity` on the held item |
| `costReductionPercent` | 20.0 | 0 – 100 | Counts as this many percent less Mana Cost |
| `floorReductionPercent` | 20.0 | 0 – 100 | Lowers `minManaCostPercent` by this many points (never below 0) |

### `[potions]`

| Option | Default | Range | Meaning |
|---|---|---|---|
| `manaPotionPercentPerLevel` | 25.0 | 0 – 1000 | Mana Restoration: percent of max mana per level |
| `lingeringManaPercentPerLevel` | 5.0 | 0 – 1000 | Lingering cloud of Mana: percent of max mana per level and second; no Mana Sickness (since 0.2.1) |
| `manaSicknessSeconds` | 20 | 0 – 86400 | Mana Sickness after every mana restoration except lingering clouds, in seconds (0 = off) |
| `manaSicknessRestorePercent` | 25.0 | 0 – 100 | During Mana Sickness a restoration gives this percentage of its normal amount |
| `magicalStabilityManaCost` | 0.15 | 0 – 10 | Magical Stability: `mana_cost` −this value per level |
| `magicalStabilityDurationSeconds` | 180 | 1 – 86400 | Duration of the Potion of Magical Stability |
| `longMagicalStabilityDurationSeconds` | 480 | 1 – 86400 | Duration of the long Potion of Magical Stability |
| `borrowedPowerDurationSeconds` | 30 | 1 – 86400 | Duration of the Potion of Borrowed Power |
| `borrowedPowerDebtPercent` | 50.0 | 0 – 1000 | Borrowed Power: spells may take mana down to −(this % of max mana) |
| `backlashMode` | `PERCENT_MAX_HEALTH` | `PERCENT_MAX_HEALTH`, `FLAT` | How the Borrowed Power backlash is calculated (configs from before 0.2.0 get `PERCENT_MAX_HEALTH` automatically) |
| `backlashHealthPercentPer10Percent` | 10.0 | 0 – 1000 | `PERCENT_MAX_HEALTH`: percent of max health per 10 % of max mana in debt |
| `backlashMaxHealthPercent` | 50.0 | 0 – 10000 | `PERCENT_MAX_HEALTH`: maximum backlash in percent of max health |
| `backlashDamagePer10Percent` | 2.0 | 0 – 1000 | `FLAT`: backlash damage per 10 % of max mana in debt |
| `backlashMaxDamage` | 10.0 | 0 – 100000 | `FLAT`: maximum backlash damage |
| `manaHarvestDurationSeconds` | 180 | 1 – 86400 | Duration of the Potion of Mana Harvest (since 0.3.0) |
| `longManaHarvestDurationSeconds` | 480 | 1 – 86400 | Duration of the long Potion of Mana Harvest |
| `strongManaHarvestDurationSeconds` | 90 | 1 – 86400 | Duration of the Potion of Mana Harvest II |

### `[mana_orbs]`

Since 0.3.0. Rules and examples: [Mana Orbs](Mana-Orbs).

| Option | Default | Range | Meaning |
|---|---|---|---|
| `enabled` | true | | Mana orbs on/off; off = no new orbs, orbs on the ground disappear |
| `orbManaPercent` | 3.0 | 0 – 100 | Mana per orb in % of the picker's max mana, debt first |
| `orbLifetimeSeconds` | 30 | 1 – 3600 | How long an orb lies on the ground |
| `maxOrbsPerStack` | 5 | 1 – 100 | At most this many orbs merge into one; a touch takes the whole orb (5 × 3 % = 15 %), full orbs sparkle; 1 = no merging |
| `killBaseChancePercent` | 0.0 | 0 – 100 | Chance per kill without Mana Harvest (0 = only with the potion) |
| `killChancePercentPerLevel` | 50.0 | 0 – 100 | Added per level of Mana Harvest |
| `extraKillPercent` | 25.0 | 0 – 100 | Further kills of the same player in the same tick get this % of the chance |
| `killCooldownSeconds` | 0.0 | 0 – 3600 | After a kill dropped orbs, no kill orbs for this player for this time (0 = off) |
| `killMobCategories` | `["MONSTER"]` | mob category names | Which mobs can drop orbs (data file entries always can) |
| `bossKillOrbs` | 0 | 0 – 64 | Orbs when a boss dies |
| `bossHitBaseChancePercent` | 0.0 | 0 – 100 | Chance per hit on a boss without Mana Harvest |
| `bossHitChancePercentPerLevel` | 10.0 | 0 – 100 | Added per level of Mana Harvest |
| `bossHitCooldownSeconds` | 3.0 | 0 – 3600 | At most one orb from boss hits per player in this time (0 = no limit) |
| `bossOrbMinDistance` / `bossOrbMaxDistance` | 2.0 / 4.0 | 0 – 16 | Where a boss-hit orb appears around the player |

## Jewelry: `runelessrpg-jewelry-server.toml`

Since 0.5.0, only with Curios API. See [Jewelry and sets](Jewelry-and-Sets) and, since 0.6.0, [Relics](Relics). A value of 0
removes that value from the item.
Changes also apply to worn items; a value raised from 0 counts after putting the item on again.

| Section | Option | Default | Range |
|---|---|---|---|
| `[wellspring_band]` | `maxManaPercent` | 20.0 | 0 – 1000 |
| | `maxMana` | 8.0 | 0 – 100000 |
| | `manaRegen` (per second) | 0.2 | 0 – 1000 |
| `[tranquil_pendant]` | `maxMana` | 12.0 | 0 – 100000 |
| | `manaRegenPercent` | 10.0 | 0 – 1000 |
| | `manaCostReductionPercent` | 6.0 | 0 – 100 |
| `[hungering_band]` | `manaLeechPercent` | 2.0 | 0 – 100 |
| | `attackSpeedPercent` (also ranged haste with Ranged Weapon API) | 5.0 | 0 – 1000 |
| | `maxMana` | 8.0 | 0 – 100000 |
| `[arcane_echo]` | `spellManaLeechPercent` | 1.5 | 0 – 100 |
| | `spellPowerPercent` | 8.0 | 0 – 1000 |
| | `spellCritChancePercent` | 3.0 | 0 – 100 |
| `[ascendant_signet]` | `overchargePercent` | 10.0 | 0 – 1000 |
| | `spellHastePercent` | 4.0 | 0 – 1000 |
| `[ascendant_amulet]` | `maxMana` | 15.0 | 0 – 100000 |
| | `spellCritDamagePercent` | 10.0 | 0 – 1000 |
| `[bloodprice_ring]` | `attackDamagePercent` (also ranged damage with Ranged Weapon API) | 6.0 | 0 – 1000 |
| | `manaLeechPercent` | 1.5 | 0 – 100 |
| `[bloodprice_talisman]` | `maxHealth` (2 = one heart) | 4.0 | 0 – 1024 |
| | `maxMana` | 10.0 | 0 – 100000 |
| `[lapis_band]` (since 0.6.0) | `maxMana` | 4.0 | 0 – 100000 |
| `[amethyst_charm]` (since 0.6.0) | `manaRegen` (per second) | 0.15 | 0 – 1000 |
| `[bound_mana_shard]` (since 0.6.0) | `maxMana` | 6.0 | 0 – 100000 |
| | `manaRegen` (per second) | 0.1 | 0 – 1000 |

Relics with an effect (since 0.6.0):

| Section | Option | Default | Range | Meaning |
|---|---|---|---|---|
| `[echoing_bell]` | `chancePercent` | 10.0 | 0 – 100 | Chance per counted hit (one roll per tick, none at full mana) |
| | `mana` | 5.0 | 0 – 100000 | Mana of a proc, pays back debt first |
| | `cooldownSeconds` | 20.0 | 0 – 3600 | Cooldown after a proc; the bell cannot be taken off meanwhile |
| `[lens_of_clarity]` | `manaCostReductionPercent` | 25.0 | 0 – 100 | Clarity lowers Mana Cost by this many points; the floor still applies |
| | `durationSeconds` | 8.0 | 0.05 – 3600 | Duration of Clarity |
| | `cooldownSeconds` | 60.0 | 0 – 3600 | Cooldown of the lens, not shortened by spell haste |

Duration and cooldown of the lens are written into its spell `runelessrpg:lens_of_clarity` on the server and the client. A data
pack that replaces the spell file can change everything else, these two values come from the config.

| Section | Option | Default | Range | Meaning |
|---|---|---|---|---|
| `[ascendant_set]` | `enabled` | true | | Set bonus on/off |
| | `maxCharges` | 5 | 1 – 100 | Most charges |
| | `overchargePercentPerCharge` | 8.0 | 0 – 1000 | Overcharge per charge |
| | `chargeSeconds` | 4.0 | 0.1 – 3600 | All charges are lost this long after the last cast or channel tick |
| `[bloodprice_set]` | `enabled` | true | | Set bonus on/off |
| | `manaPerHealth` | 2.0 | 0.01 – 1000 | Missing mana one health point pays for |
| | `minHealthPercent` | 30.0 | 0 – 100 | Never takes health below this share of max health (and never below 1) |
| `[loot]` | `mode` | `AUTO` | `AUTO`, `ALWAYS`, `OFF` | RunelessRPG's own loot for rings and amulets: only without Jewelry (RPG Series), always, or never |
| | `uniques` | 5 tables | `"<loot table> <chance in percent>"` | One random item from `#runelessrpg:jewelry/uniques` |
| | `setPieces` | 3 tables | same | One random item from `#runelessrpg:jewelry/set_pieces` |
| | `starterJewelry` (since 0.6.0) | 4 tables | same | One random item from `#runelessrpg:jewelry/starter` |
| | `relicMode` (since 0.6.0) | `AUTO` | `AUTO`, `ALWAYS`, `OFF` | RunelessRPG's own loot for relics: only without Relics (RPG Series), always, or never |
| | `relics` (since 0.6.0) | 6 tables | same | One random item from `#runelessrpg:relics` |

The loot tables must be the ones the game opens directly (`trial_chambers/reward_ominous`, not `reward_ominous_unique`).

## Common: `runelessrpg-common.toml`

### `[brewing]`

| Option | Default | Recipe |
|---|---|---|
| `manaIngredient` | `minecraft:lapis_lazuli` | Awkward Potion → Potion of Mana |
| `strongManaIngredient` | `minecraft:glowstone_dust` | Potion of Mana → Potion of Mana II |
| `magicalStabilityIngredient` | `minecraft:amethyst_shard` | Potion of Mana → Potion of Magical Stability |
| `longMagicalStabilityIngredient` | `minecraft:redstone` | Potion of Magical Stability → long version |
| `borrowedPowerIngredient` | `minecraft:fermented_spider_eye` | Potion of Mana → Potion of Borrowed Power |
| `manaHarvestIngredient` | `minecraft:rabbit_foot` | Potion of Mana → Potion of Mana Harvest |
| `longManaHarvestIngredient` | `minecraft:redstone` | Potion of Mana Harvest → long version |
| `strongManaHarvestIngredient` | `minecraft:glowstone_dust` | Potion of Mana Harvest → Potion of Mana Harvest II |

An empty value disables the recipe; an invalid id disables it with a warning.

## Client: `runelessrpg-client.toml`

### `[hud]` (mana display)

| Option | Default | Range | Meaning |
|---|---|---|---|
| `visible` | true | | Show the mana display |
| `anchor` | `MIKI_RIGHT` | see [Mana HUD](Mana-HUD#anchors) | Screen anchor |
| `offsetX` | 0 | −10000 – 10000 | Horizontal offset in GUI pixels (positive = right) |
| `offsetY` | 0 | −10000 – 10000 | Vertical offset in GUI pixels (positive = down) |
| `scale` | 1.0 | 0.25 – 4 | Size; at the level anchors `MIKI` and `THIN` only get thicker, up to 2.5 |
| `style` | `AUTO` | `AUTO`, `THIN`, `MIKI`, `VERTICAL`, `MIKI_DIAMOND`, `MIKI_BAND` | Look, see [Mana HUD](Mana-HUD#styles) |
| `bandWidth` | 7 | 3 – 16 | Width of `MIKI_BAND` in GUI pixels |
| `bandGap` | 2 | 0 – 8 | Gap between `MIKI_BAND` and Miki's diamond |
| `animatedFill` | true | | Moving, shimmering fill (`MIKI_DIAMOND`, `MIKI_BAND`, `MIKI`) |
| `animationSpeed` | 1.0 | 0.1 – 3 | Speed of the moving fill |
| `fillColor` | `#3A7BFF` | `#RRGGBB` | Fill color |
| `debtColor` | `#B02020` | `#RRGGBB` | Color of negative mana |
| `drawBehindMikiHud` | true | | Draw behind the hotbar and Miki's HUD (`false`: in front) |
| `hideInCreative` | true | | Hide in creative mode |
| `hideInSpectator` | true | | Hide in spectator mode |

### `[text]` (mana number)

| Option | Default | Range | Meaning |
|---|---|---|---|
| `visible` | true | | Show the number |
| `attachToBar` | true | | Positioned relative to the display (`false`: own anchor) |
| `anchor` | `BOTTOM_CENTER` | screen or Miki anchors | Anchor when not attached |
| `offsetX` | 0 | −10000 – 10000 | Offset from the default place (attached) or from the anchor |
| `offsetY` | 0 | −10000 – 10000 | Same, vertical |
| `scale` | 1.0 | 0.25 – 4 | Size; snaps to sharp sizes. Attached with offset 0 and scale 1 the number is fitted automatically |
| `textMode` | `CURRENT` | `NONE`, `CURRENT`, `CURRENT_MAX`, `PERCENT` | Text, from 1000 shortened ("1.5k") |
| `textFont` | `VANILLA` | `VANILLA`, `PIXEL` | Minecraft font or own pixel digits |
| `textOutline` | true | | Dark outline (`false`: drop shadow) |
| `textVisibility` | `ALWAYS` | `ALWAYS`, `ON_CHANGE` | Always, or for 2 s after a noticeable change |

### `[flash]`

| Option | Default | Meaning |
|---|---|---|
| `flashOnInsufficientMana` | true | Flash the display when a spell fails for lack of mana |
| `flashColor` | `#FF3030` | Flash color |

### `[mana_orbs]` (client)

Since 0.3.0. See [Mana Orbs](Mana-Orbs).

| Option | Default | Values | Meaning |
|---|---|---|---|
| `fullOrbEffect` | `BOTH` | `BOTH`, `SPARKLES`, `PULSE`, `NONE` | Effect of full mana orbs: golden sparkles and a slow pulse, only one of them, or nothing. The sparkles follow the game's particle setting (none at *Minimal*) |
