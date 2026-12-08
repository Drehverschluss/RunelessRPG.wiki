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
| Potion of Mana Harvest | Mana Harvest I: killed monsters drop [mana orbs](Mana-Orbs) (**50 %**), boss hits **10 %** | 3:00 | Potion of Mana + Rabbit's Foot |
| Potion of Mana Harvest (long) | Mana Harvest I | 8:00 | Potion of Mana Harvest + Redstone |
| Potion of Mana Harvest II | Mana Harvest II: **100 %** per kill, boss hits **20 %** | 1:30 | Potion of Mana Harvest + Glowstone Dust |

| Effect | Id | Kind |
|---|---|---|
| Mana Restoration | `runelessrpg:mana_restore` | instant, beneficial |
| Magical Stability | `runelessrpg:magical_stability` | beneficial |
| Borrowed Power | `runelessrpg:borrowed_power` | neutral |
| Mana Sickness | `runelessrpg:mana_sickness` | harmful, no particles |
| Mana Harvest | `runelessrpg:mana_harvest` | beneficial (since 0.3.0) |

Potion ids: `runelessrpg:mana`, `runelessrpg:strong_mana`, `runelessrpg:magical_stability`,
`runelessrpg:long_magical_stability`, `runelessrpg:borrowed_power`, `runelessrpg:mana_harvest`,
`runelessrpg:long_mana_harvest`, `runelessrpg:strong_mana_harvest`.

## Tooltips

Since 0.2.1 the tooltip of a potion, splash potion, lingering potion or tipped arrow explains its RunelessRPG effect
in up to two gray lines right below the effect line. They are always visible, also in the creative inventory and in
JEI.

![Borrowed Power tooltip](https://raw.githubusercontent.com/Drehverschluss/RunelessRPG/main/docs/images/tooltip-potion-borrowed-power.png)

| Effect | Lines (default config) |
|---|---|
| Mana Restoration | "Restores 25% of max mana, debt first." (splash: "up to 25%", arrow: "On hit: …"), then "Then Mana Sickness for 20 s: further mana potions work at 25%." Lingering: "Restores 5% of max mana each second in the cloud, debt first." and "Causes no Mana Sickness and is not weakened by it." |
| Magical Stability | "Mana cost still never drops below 50%." (the "When Applied" line below shows the −15 % itself) |
| Borrowed Power | "Cast spells into debt, down to -50% of max mana." and "Still in debt when it ends: lose 10% max health per 10% debt (max 50%)." With `backlashMode = "FLAT"`: "lose 2 health per 10% debt (max 10)." |
| Mana Harvest | "Killed monsters drop a mana orb (50% chance, 3% of max mana)." and "Bosses: 10% chance per hit, at most one orb every 3 s." (II: 100 % and 20 %) |

- The numbers come from the server config (`[potions]`, and `minManaCostPercent` from `[casting]`). The server sends
  them on login and again whenever the config file changes, so the tooltips follow a config reload without
  reconnecting.
- Lines for switched-off values are left out: no Mana Sickness line with `manaSicknessSeconds = 0`, no backlash line
  when its values are 0. With `manaSicknessRestorePercent = 0` the line says that further potions do nothing.
- Effect description mods such as Just Enough Effect Descriptions (JEED) show a longer description from the keys
  `effect.runelessrpg.<id>.description` (all five effects, English and German). These texts mention the default
  values; packs with other values can change them with a resource pack.

### Mana Restoration

- Restores (level × `manaPotionPercentPerLevel`) % of max mana, default 25 % per level.
- Pays debt back first and never fills above max mana.
- Every restoration gives [Mana Sickness](#mana-sickness), except lingering clouds.
- Splash potions restore less at the edge of the splash, exactly like Instant Health. A tipped arrow restores the full
  amount to the player it hits.
- Only players have mana; other entities are not affected.

#### Lingering Potion of Mana

The gentle group potion: a little mana over a few seconds, without the cooldown.

- The cloud applies its effect once per second to every player inside. Each application restores
  (level × `lingeringManaPercentPerLevel`) % of max mana, default **5 %** for Mana I and **10 %** for Mana II, debt first.
- It **causes no Mana Sickness and is not weakened by it**: a player who just drank a Potion of Mana still gets the full
  5 % per second, and the cloud does not renew the sickness.
- The cloud shrinks with every application (vanilla behavior). One player alone gets about five applications (about
  25 % / 50 % in total); every other player or mob in the cloud uses it up faster, so a group shares it.

![Potion tooltip](https://raw.githubusercontent.com/Drehverschluss/RunelessRPG/main/docs/images/tooltip-potion-mana.png)

### Mana Sickness

A cooldown for Potions of Mana, so splash potions and stacks of potions cannot refill the pool again and again.

- Every mana restoration gives Mana Sickness for `manaSicknessSeconds` (default **20 s**), or renews it to the full
  duration: drinking, a splash potion and a tipped arrow alike. Lingering clouds are the exception (see
  [Lingering Potion of Mana](#lingering-potion-of-mana)).
- During Mana Sickness a mana restoration gives only `manaSicknessRestorePercent` (default **25 %**) of its normal
  amount. That reduced amount still pays debt back first. Example with 182 max mana: a Potion of Mana II restores 91,
  a second one right after it 22.75.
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
- With the [Bloodprice set](Jewelry-and-Sets#bloodprice), health pays first and only the rest becomes debt. The backlash can then
  kill you, because you are already low on health.

### Mana Harvest

Since 0.3.0. While a player has Mana Harvest, the monsters they kill drop [mana orbs](Mana-Orbs) and their hits on
bosses create orbs nearby.

![Potion of Mana Harvest](https://raw.githubusercontent.com/Drehverschluss/RunelessRPG/main/docs/images/tooltip-potion-mana-harvest.png)

- **Kills:** level × `killChancePercentPerLevel` (50) % per kill: I = 50 %, II = 100 %, plus `killBaseChancePercent`
  (0). Further kills in the same tick (area spells) get 25 % of the chance.
- **Bosses:** no orbs when they die; each hit has level × `bossHitChancePercentPerLevel` (10) % chance, at most one orb
  every 3 seconds per player. The orb appears 2 to 4 blocks around the player.
- The effect counts for the player who kills or hits. Splash, lingering and tipped arrow forms give it to whoever they
  hit, with the usual shorter durations (lingering ÷ 4, arrow ÷ 8).
- It restores no mana itself and causes no Mana Sickness. Each orb restores 3 % of max mana.
- All rules, bosses and per-mob values: [Mana Orbs](Mana-Orbs).

## Configuration

Values are in the server config `[potions]`, the brewing ingredients in the common config `[brewing]`:

| File | Option | Default |
|---|---|---|
| `runelessrpg-server.toml` | `manaPotionPercentPerLevel` | 25.0 |
| | `lingeringManaPercentPerLevel` | 5.0 |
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
| | `manaHarvestDurationSeconds` | 180 |
| | `longManaHarvestDurationSeconds` | 480 |
| | `strongManaHarvestDurationSeconds` | 90 |
| `runelessrpg-common.toml` | `manaIngredient` | `minecraft:lapis_lazuli` |
| | `strongManaIngredient` | `minecraft:glowstone_dust` |
| | `magicalStabilityIngredient` | `minecraft:amethyst_shard` |
| | `longMagicalStabilityIngredient` | `minecraft:redstone` |
| | `borrowedPowerIngredient` | `minecraft:fermented_spider_eye` |
| | `manaHarvestIngredient` | `minecraft:rabbit_foot` |
| | `longManaHarvestIngredient` | `minecraft:redstone` |
| | `strongManaHarvestIngredient` | `minecraft:glowstone_dust` |

The values of the orbs themselves are in `[mana_orbs]`, see [Configuration](Configuration#mana_orbs).

- Durations are read when a potion takes effect, so they also apply to potions that were brewed before the change.
- An empty ingredient switches that recipe off; an id that names no item switches it off with a warning in the log.
  Brewing recipes are built on client and server at start-up, so ingredient changes need a restart of both, and the
  common config should be the same on server and clients.
