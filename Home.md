# RunelessRPG

RunelessRPG is a mana system for [Spell Engine](https://modrinth.com/mod/spell-engine) on Minecraft 1.21.1 (NeoForge).
Spells, class skills and weapon skills cost **mana instead of runes**. Every player has a mana pool that regenerates
over time, gear and potions make it bigger or faster, and a mana display sits next to the hotbar.

It is built for **pack developers**: base values, costs per spell tier, categories, multipliers and the mana mode are
config options; which spell belongs to which category is a spell tag; single spells can get their own cost from a
datapack. Nothing is tied to one pack.

![Overview](https://raw.githubusercontent.com/Drehverschluss/RunelessRPG/main/docs/images/overview.png)

## At a glance

- **Mana instead of runes**: rune costs of Spell Engine spells are replaced by mana. Runes are never consumed, arrows
  stay as they are. See [Spell costs](Spell-Costs).
- **Six attributes**: Max Mana, Mana Regeneration, Mana Cost, Overcharge, Mana Leech and Spell Mana Leech, usable on
  any gear. See [Mana and attributes](Mana-and-Attributes).
- **Cost by tier**: a table of base costs per spell tier (4, 5, 7, 10, 14, 18) and a multiplier per category
  (spells, class skills, weapon skills, item abilities), with built-in factors that balance the RPG Series wizard
  schools.
- **Channeled spells** pay while they channel: stopping early is cheaper, interrupting still sets the cooldown.
- **Overcharge and leech**: spend more mana for more damage and healing; win mana back with weapon and spell hits
  (weapon leech limited per second). See [Overcharge and leech](Overcharge-and-Leech).
- **Mana HUD** with six styles, docking at Miki's Fantasy HUD, a layout editor and its own mana number. See
  [Mana HUD](Mana-HUD).
- **Nine enchantments** (seven mana enchantments, two loot-only leech enchantments) and **mana potions** (Potion of
  Mana with a short Mana Sickness, Magical Stability, Borrowed Power). See
  [[Enchantments]] and [[Potions]].
- **Mana orbs**: with the Potion of Mana Harvest, killed monsters and boss hits drop orbs that restore mana. See
  [Mana Orbs](Mana-Orbs).
- **Rings, amulets and sets** with Curios API: two craftable starter pieces, four uniques and two sets with a bonus (charges
  that give Overcharge, or paying missing mana with health). See [Jewelry and sets](Jewelry-and-Sets).
- **Relics** with Curios API: three small relics for Spell Engine's trinket slot (more max mana, mana back on hits, lower
  mana costs for a few seconds). See [Relics](Relics).
- **Apotheosis affixes** for all six attributes when Apotheosis is installed. See
  [Apotheosis affixes](Apotheosis-Affixes).
- **Commands, API and events** for packs and other mods. See [[Commands]] and [API and events](API-and-Events).

## Quick start

1. Install NeoForge `21.1` for Minecraft `1.21.1` and Spell Engine `1.10.0` or newer (it brings Spell Power, Cloth
   Config and playerAnimator with it).
2. Put the RunelessRPG jar into the `mods` folder of the **server and every client**.
3. Play. Every player starts with 20 mana and 0.5 mana per second. Spells that cost runes now cost mana; the cost is
   shown in the spell tooltip.

**Without any optional mod**, the mana bar sits beside the hotbar, every Spell Engine spell that costs runes costs
mana instead, and the class skills and weapon skills listed in the bundled tags cost mana as soon as their mods are
installed. Enchantments and potions are always there. Affixes only exist with Apotheosis, rings, amulets and relics only
with Curios API; the bar docks at Miki's
Fantasy HUD only when that is installed.

## Pages

| Page | Content |
|---|---|
| [Mana and attributes](Mana-and-Attributes) | Mana pool, regeneration, the six attributes, respawn, debt |
| [Spell costs](Spell-Costs) | Categories, tier table, built-in RPG Series costs, cost formula, channeled spells, mana modes, creative, Spell Infinity |
| [Overcharge and leech](Overcharge-and-Leech) | Overcharge, Mana Leech, Spell Mana Leech and what counts |
| [Mana HUD](Mana-HUD) | Styles, anchors, layout editor, mana number, Miki's Fantasy HUD |
| [[Enchantments]] | The nine enchantments (mana and leech), item tags, availability |
| [[Potions]] | Potions and effects, Mana Sickness, brewing, Borrowed Power backlash, Mana Harvest |
| [Mana Orbs](Mana-Orbs) | Mana orbs from kills and boss hits, per-mob values, orbs without the potion |
| [Jewelry and sets](Jewelry-and-Sets) | Starter jewelry and its recipes, unique rings and amulets, the sets Ascendant and Bloodprice, where to find them |
| [Relics](Relics) | Bound Mana Shard, Echoing Bell, Lens of Clarity, which hits count, where to find them |
| [Apotheosis affixes](Apotheosis-Affixes) | The six affixes, the `runelessrpg:attribute` affix type |
| [[Configuration]] | All options of the server, jewelry (and relics), common and client config |
| [Datapacks and tags](Datapacks-and-Tags) | All tags, per-spell costs, the cost report |
| [[Commands]] | All `/runelessrpg` commands |
| [API and events](API-and-Events) | `RunelessApi`, `ManaCostEvent`, `ManaChangeEvent`, Java and KubeJS examples, experimental API for other mana systems, Overcharge for their spells and HUD mods with their own mana display |
| [Pack integration](Pack-Integration) | Mana on gear, Dungeon Difficulty, attribute icons, balancing |
| [[Compatibility]] | Required and optional mods, tested versions, dedicated servers |
| [[FAQ]] | Common questions |
| [[Credits]] | Credits and licenses |
