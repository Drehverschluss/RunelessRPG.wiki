# Potions

All potions use the vanilla bottle (colored by their effect), so the splash and lingering versions and tipped arrows
exist automatically and are made like their vanilla counterparts: gunpowder for splash, dragon's breath for lingering,
and a lingering potion with eight arrows in the crafting grid for tipped arrows.

![Effects in the inventory](https://raw.githubusercontent.com/Drehverschluss/RunelessRPG/main/docs/images/potion-effects.png)

## Potions and effects

| Potion | Effect | Duration | Brewing (default) |
|---|---|---|---|
| Potion of Mana | Mana Restoration I: restores **25 %** of max mana at once | instant | Awkward Potion + Lapis Lazuli |
| Potion of Mana II | Mana Restoration II: restores **50 %** of max mana at once | instant | Potion of Mana + Glowstone Dust |
| Potion of Magical Stability | Magical Stability: **−15 % Mana Cost** | 3:00 | Potion of Mana + Amethyst Shard |
| Potion of Magical Stability (long) | Magical Stability | 8:00 | Potion of Magical Stability + Redstone |
| Potion of Borrowed Power | Borrowed Power: cast into debt down to **−50 % of max mana** | 0:30 | Potion of Mana + Fermented Spider Eye |

| Effect | Id | Kind |
|---|---|---|
| Mana Restoration | `runelessrpg:mana_restore` | instant, beneficial |
| Magical Stability | `runelessrpg:magical_stability` | beneficial |
| Borrowed Power | `runelessrpg:borrowed_power` | neutral |
| Mana Sickness | `runelessrpg:mana_sickness` | harmful, no particles |

Potion ids: `runelessrpg:mana`, `runelessrpg:strong_mana`, `runelessrpg:magical_stability`,
`runelessrpg:long_magical_stability`, `runelessrpg:borrowed_power`.

### Mana Restoration

- Restores (level × `manaPotionPercentPerLevel`) % of max mana, default 25 % per level.
- Pays debt back first and never fills above max mana.
- Every restoration gives [Mana Sickness](#mana-sickness).
- Splash potions restore less at the edge of the splash, exactly like Instant Health; lingering clouds and tipped arrows
  work like their vanilla counterparts.
- Only players have mana; other entities are not affected.

![Potion tooltip](https://raw.githubusercontent.com/Drehverschluss/RunelessRPG/main/docs/images/tooltip-potion-mana.png)

### Mana Sickness

A cooldown for Potions of Mana, so splash potions and stacks of potions cannot refill the pool again and again.

- Every mana restoration gives Mana Sickness for `manaSicknessSeconds` (default **20 s**), or renews it to the full
  duration: drinking, a splash potion, each application of a lingering cloud and a tipped arrow alike.
- During Mana Sickness a mana restoration gives only `manaSicknessRestorePercent` (default **25 %**) of its normal
  amount. That reduced amount still pays debt back first. Example with 182 max mana: a Potion of Mana II restores 91,
  a second one right after it 22.75.
- A lingering cloud of Mana II gives 25 % of max mana at its first touch, then 6.25 % per further application (without
  Mana Sickness it would give up to 150 %).
- **Milk and totems do not remove it**, otherwise a bucket of milk would skip the cooldown. Death removes it, and so
  does `/effect clear`.
- Only Potions of Mana cause it; Magical Stability and Borrowed Power do not.
- `manaSicknessSeconds = 0` turns it off; `manaSicknessRestorePercent = 0` makes further potions do nothing while it
  lasts.
- The effect shows an icon but no particles.

### Magical Stability

A modifier of −`magicalStabilityManaCost` (default 0.15 = −15 %) per level on `runelessrpg:mana_cost`. The floor of
Mana Cost (`minManaCostPercent`) still applies.

### Borrowed Power

The emergency potion for hard fights in the `FULL_COST` mana mode:

- While it is active, spells may take the mana down to −(`borrowedPowerDebtPercent` % of max mana), default −50 %, in
  every mana mode. If the mana mode itself allows more debt, the more generous rule applies.
- **Backlash**: when the effect ends with mana below 0, the player takes damage. `backlashMode` decides how much:

  | `backlashMode` | Damage |
  |---|---|
  | `PERCENT_MAX_HEALTH` (default) | debt in % of max mana ÷ 10 × `backlashHealthPercentPer10Percent` (10) % of max health, at most `backlashMaxHealthPercent` (50) % of max health |
  | `FLAT` | debt in % of max mana ÷ 10 × `backlashDamagePer10Percent` (2), at most `backlashMaxDamage` (10) |

  With the defaults: 10 % of max health per 10 % debt, at most half of the max health. With 20 health that is the
  same as the old fixed values (10 damage at 50 % debt); with more health the backlash grows with it. Example: max
  mana 40, mana −12 → 30 % debt → 30 % of max health (6 damage with 20 health, 60 with 200). Max health counts at the
  moment of the backlash.
- Configs from before 0.2.0 get `backlashMode = "PERCENT_MAX_HEALTH"` automatically. `"FLAT"` brings the old
  behavior back.
- The backlash happens when the effect runs out **and** when it is removed (milk, `/effect clear`, a totem). Drinking
  the potion again before it ends renews it without a backlash; dying while it is active does not cause one either.
- The damage type `runelessrpg:mana_backlash` ignores armor and enchantments and is in `#minecraft:bypasses_armor`,
  `#minecraft:bypasses_enchantments` and `#minecraft:bypasses_cooldown`. Death message: "… overdrew their mana".
- The debt itself stays; regeneration pays it back.

## Configuration

Values are in the server config `[potions]`, the brewing ingredients in the common config `[brewing]`:

| File | Option | Default |
|---|---|---|
| `runelessrpg-server.toml` | `manaPotionPercentPerLevel` | 25.0 |
| | `manaSicknessSeconds` | 20 |
| | `manaSicknessRestorePercent` | 25.0 |
| | `magicalStabilityManaCost` | 0.15 |
| | `magicalStabilityDurationSeconds` | 180 |
| | `longMagicalStabilityDurationSeconds` | 480 |
| | `borrowedPowerDurationSeconds` | 30 |
| | `borrowedPowerDebtPercent` | 50.0 |
| | `backlashMode` | `PERCENT_MAX_HEALTH` |
| | `backlashHealthPercentPer10Percent` | 10.0 |
| | `backlashMaxHealthPercent` | 50.0 |
| | `backlashDamagePer10Percent` | 2.0 (`FLAT` only) |
| | `backlashMaxDamage` | 10.0 (`FLAT` only) |
| `runelessrpg-common.toml` | `manaIngredient` | `minecraft:lapis_lazuli` |
| | `strongManaIngredient` | `minecraft:glowstone_dust` |
| | `magicalStabilityIngredient` | `minecraft:amethyst_shard` |
| | `longMagicalStabilityIngredient` | `minecraft:redstone` |
| | `borrowedPowerIngredient` | `minecraft:fermented_spider_eye` |

- Durations are read when a potion takes effect, so they also apply to potions that were brewed before the change.
- An empty ingredient switches that recipe off; an id that names no item switches it off with a warning in the log.
  Brewing recipes are built on client and server at start-up, so ingredient changes need a restart of both, and the
  common config should be the same on server and clients.
