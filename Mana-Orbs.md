# Mana Orbs

Since 0.3.0. Mana orbs are small blue orbs on the ground. Whoever picks one up gets mana back. By default they only
drop while a player has the [Potion of Mana Harvest](Potions#mana-harvest); packs can also turn them on without it.

![Mana orbs on the ground](https://raw.githubusercontent.com/Drehverschluss/RunelessRPG/main/docs/images/mana-orbs.png)

## The orb

| | Default |
|---|---|
| Entity | `runelessrpg:mana_orb` |
| Mana | 3 % of the max mana of the player who picks it up (`orbManaPercent`), debt first |
| Lifetime | 30 seconds on the ground (`orbLifetimeSeconds`) |
| Merging | at most 5 orbs into one big orb (`maxOrbsPerStack`) |
| Picking up | any player, on touch, the **whole orb at once**, also with full mana (then the orb is used up); never mobs or spectators |

- Orbs **do not fly to players**. They fall like experience orbs, float up in water and stay where they land.
- Nearby orbs **merge** into one bigger orb, up to `maxOrbsPerStack` (default **5**). Orbs fill up to the limit, the
  rest stays as an orb of its own: 7 orbs on one spot give 5 + 2, 23 give 4 × 5 + 3. Full orbs take no more.
- The size of an orb grows with the number of orbs in it, up to 5.
- A touch takes the **whole orb at once**: number of orbs × `orbManaPercent`, so a full orb gives 5 × 3 % = **15 %**
  of max mana in one go, debt first. You see at a glance what an orb is worth and decide whether to take it or leave
  it to a team mate. Walking over it with almost full mana wastes the whole orb. If two players touch an orb in the
  same tick, one of them gets all of it. A player picks up at most one orb every 2 ticks.
- **Full orbs sparkle**: golden sparks rise slowly from them and they pulse gently in brightness and size, so you spot
  them on the ground. Each player can change this in the client config (`fullOrbEffect`: both, only sparkles, only the
  pulse, or nothing); the sparkles follow the game's particle setting (none at *Minimal*). With
  `maxOrbsPerStack = 1` orbs never merge and never sparkle.
- Orbs **cannot be destroyed**: explosions, fire, lava, wither skulls and boss attacks do nothing to them. In lava they
  are thrown up like experience orbs. Below the world they disappear.
- Orbs neither cause [Mana Sickness](Potions#mana-sickness) nor are they weakened by it.
- Picking one up fires `ManaChangeEvent` with the reason `ORB` (see [API and events](API-and-Events)).
- `enabled = false` turns everything off; orbs already on the ground disappear.

## Orbs from kills

A mob drops orbs when it dies and **all** of these apply:

- A real player killed it, by the same rules as experience: the player hit the mob in the last 5 seconds (also with
  arrows, spells or their tamed pet), `doMobLoot` is on, and no other mod cancelled the experience drop. Mob farms,
  deployers and killer blocks use fake players; those **never** count.
- The mob is not in `#runelessrpg:no_mana_orbs` and not a boss (bosses have their own rules below).
- Its category is in `killMobCategories` (default `["MONSTER"]`), **or** a [data file](#per-mob-values) has an entry
  for it.

**Chance per kill:**

```
chance = (base chance + Mana Harvest level × killChancePercentPerLevel) × factor, at most 100 %
```

- Base chance: `killBaseChancePercent` (default **0**), or the `baseChance` of a data file entry.
- `killChancePercentPerLevel` default **50**: Mana Harvest I = 50 %, II = 100 %.
- `factor` and `count` come from the data files (default 1 and 1).
- **Several kills in the same tick** (area spells): the first kill gets the full chance, every further kill of the same
  player in that tick `extraKillPercent` (default **25 %**) of it. With Mana Harvest II, ten kills by one Meteor give
  about 3.25 orbs on average, with I about 1.6. Single kills one after the other always get the full chance.
- Optional `killCooldownSeconds` (default 0 = off): after a kill dropped orbs, kills of this player drop none for this
  many seconds.
- Looting changes nothing.

## Bosses

Bosses are the mobs in `#runelessrpg:mana_orb_bosses`. The tag contains `#c:bosses` (Wither, Ender Dragon and the
bosses that mods put there, e.g. L_Ender's Cataclysm, Bosses of Mass Destruction, Mowzie's Mobs). Add bosses of other
mods yourself, see [Datapacks and tags](Datapacks-and-Tags#entity-type-tags).

- **No orbs when a boss dies** (`bossKillOrbs = 0`): after the fight they would be useless.
- **Orbs while fighting**: every hit the player causes on a boss creates an orb with
  `bossHitBaseChancePercent` (0) + level × `bossHitChancePercentPerLevel` (10) %, so 10 % with Mana Harvest I and 20 %
  with II. Melee, arrows, spells, channel ticks, spell clouds and summons count; thorns do not
  (damage type tag `#runelessrpg:mana_orbs/ignored_damage`).
- At most one orb from boss hits per player every `bossHitCooldownSeconds` (3) seconds, so a fast weapon is hardly
  better than a slow one. This cooldown only applies to boss hits.
- The orb appears on free ground 2 to 4 blocks around the player who hit (`bossOrbMinDistance`,
  `bossOrbMaxDistance`): on solid floor, not inside blocks, not in lava, in sight of the player. Spellcasters at range
  and team mates can pick it up, also when the boss flies. Without such a spot (flying, standing on a pillar, above the
  void) the orb appears at the player's feet and is picked up right away.
- Mobs that fight next to a boss are normal mobs and follow the kill rules.

## Per-mob values

Data files `data/<namespace>/runelessrpg/mana_orbs/*.json` in a datapack (or KubeJS `kubejs/data/...`):

```json
{
  "mobs": {
    "minecraft:creeper": { "factor": 2.0 },
    "minecraft:enderman": { "factor": 0 },
    "minecraft:piglin_brute": { "count": 3 },
    "#c:mini_bosses": { "baseChance": 25, "count": 2 }
  }
}
```

| Field | Default | Meaning |
|---|---|---|
| `factor` | 1 | Multiplies the chance; `0` = this mob never drops orbs |
| `count` | 1 | Orbs per successful kill (1–64); more than `maxOrbsPerStack` are split into several orbs (7 = 5 + 2) |
| `baseChance` | – | Replaces `killBaseChancePercent` for this mob (0–100); the Mana Harvest bonus is added on top |

- Keys are entity ids or entity tags (`#namespace:path`).
- An entry also allows mobs outside `killMobCategories`, e.g. an animal.
- **Precedence:** `#runelessrpg:no_mana_orbs` and the boss rules first, then an entry for the entity id, then tag
  entries (the later file wins; inside one file the first matching tag).
- Files are merged in pack order; a file with the **same path** as one in a lower pack replaces it completely.
- Example: `"minecraft:pig": { "baseChance": 100, "count": 3 }` makes pigs drop three orbs on every kill, also
  without the potion.

## Orbs without the potion (for pack developers)

By default orbs only drop with Mana Harvest. To give players orbs without the potion:

- **Everywhere:** set `killBaseChancePercent` in `[mana_orbs]`, e.g. `10`. The potion then adds its bonus on top
  (I = 60 %, II = 100 %).
- **Slowed down:** add `killCooldownSeconds`, e.g. `5`, so fast mob grinding gives at most one orb drop every 5 seconds.
- **Only some mobs:** leave the base chance at 0 and give single mobs or tags a `baseChance` in a data file.
- **Bosses:** `bossHitBaseChancePercent` gives orbs from boss hits without the potion; `bossKillOrbs` drops orbs when a
  boss dies.

## Bigger or smaller orbs (for pack developers)

- `maxOrbsPerStack` (1–100, default 5) sets how many orbs merge into one. `1` turns merging off: every orb stays
  small and gives `orbManaPercent`, and no orb sparkles.
- Higher values make fewer, more valuable orbs; the orb stops growing at 5, the sparkles show when it is full.
- Lowering the value while the game runs keeps bigger orbs on the ground as they are; they take no more orbs and count
  as full. Nothing is split.
- Orbs from a data file `count` or from `bossKillOrbs` are split the same way, so no orb holds more than the limit.

All values: [Configuration](Configuration#mana_orbs).
