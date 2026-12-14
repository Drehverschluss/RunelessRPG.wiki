# Compatibility

## Required

| Mod | Version | Note |
|---|---|---|
| NeoForge | 21.1 (built against 21.1.265) | Minecraft 1.21.1 |
| Spell Engine | 1.10.0 or newer (tested 1.10.9) | Required on both sides |
| Spell Power | comes with Spell Engine (tested 1.6.0) | |
| Cloth Config, playerAnimator | come with Spell Engine | |

RunelessRPG must be installed on the **server and every client**.

## Optional

| Mod | Tested version | What it adds |
|---|---|---|
| Miki's Fantasy HUD | 1.0.8 | The mana display docks at its diamonds and level box; styles `MIKI_DIAMOND` and `MIKI_BAND`; follows its scaling |
| Apotheosis (with Apothic Attributes, Placebo) | 8.9.0 (2.11.0, 9.9.4) | Six affixes and the affix type `runelessrpg:attribute`, see [Apotheosis affixes](Apotheosis-Affixes). Declared as Apotheosis 8.9.0 or newer |
| Curios API | 9.5.1 | [Rings, amulets and sets](Jewelry-and-Sets) and [relics](Relics). Declared as Curios 9.5.1 or newer |
| Accessories with its Curios compatibility layer (needs Curios API too) | 1.1.0-beta.54 (layer 0.1.13, with Curios 9.6.1) | The same rings, amulets, sets and relics in Accessories' slots |
| Jewelry (RPG Series) | 2.5.1 | The rings and amulets are in the RPG Series loot tags instead of RunelessRPG's own loot |
| Relics (RPG Series) | 1.4.0 | The relics are in the RPG Series loot tag for tier 1 relics instead of RunelessRPG's own loot |
| Ranged Weapon API | 3.0.0 | Attack speed and attack damage on the rings also count for bows and crossbows |
| Hudscope | 0.1.2 | Shows the mana in its orb, the Ascendance charges, Clarity, and the Lens of Clarity with a gold relic frame in its skill belt |
| Gearscope | 0.3.0 | Shows the attribute icons |
| Just Enough Effect Descriptions (JEED) | 2.3.6 (with JEI 19.70) | Shows descriptions of the RunelessRPG effects (`effect.runelessrpg.<id>.description`) |
| [RunelessRPG Mana Bridge](https://www.curseforge.com/minecraft/mc-mods/runelessrpg-mana-bridge) | 0.1.0 | One shared mana pool with Iron's Spells 'n Spellbooks and Ars Nouveau; their spells pay from RunelessRPG's pool, or Iron's or Ars leads it, see its [wiki](https://github.com/Drehverschluss/RunelessRPG-Mana-Bridge/wiki) and [GitHub](https://github.com/Drehverschluss/RunelessRPG-Mana-Bridge) |
| Boss mods (L_Ender's Cataclysm, Bosses of Mass Destruction, Mowzie's Mobs and others) | – | Bosses in `#c:bosses` use the boss rules for [mana orbs](Mana-Orbs#bosses) automatically; bosses outside it can be added to `#runelessrpg:mana_orb_bosses` |
| Runes | 1.3.2 | Rune costs are recognized through its tag `#runes:runes` |
| RPG Series class mods (Wizards, Paladins & Priests, Rogues & Warriors, Archers) | 3.1.3 | Their spells and skills cost mana; class skills through the bundled tags |
| Archers Expansion, Bards RPG, Berserker RPG, Forcemaster RPG, More RPG Library, Relics, More Relics, `lne_*` add-ons | – | Listed in the bundled cost tags (optional entries); not tested in game |

Mods that are not installed are simply skipped: tag entries are optional, the affixes only load with Apotheosis, the
rings, amulets and relics only exist with Curios API, and the Miki anchors fall back to the hotbar.

## Other mods

- **Other mods' spells**: any Spell Engine spell that costs runes costs mana automatically. Skills without runes
  need a tag entry or a [per-spell cost](Datapacks-and-Tags#per-spell-costs).
- **Gear from any mod** can carry the six attributes as normal attribute modifiers, see
  [Pack integration](Pack-Integration).
- **HUD mods** can read the mana through the API and hide RunelessRPG's display, see
  [For HUD mods](API-and-Events#for-hud-mods).
- **Mobs** never pay mana and are not affected by Overcharge or leech, also when they cast Spell Engine spells.
- **Mixins**: RunelessRPG uses no `@Overwrite` and no `@Redirect`; it wraps Spell Engine and vanilla calls, so other
  mods can still wrap or cancel them.

## Dedicated servers

RunelessRPG is tested on a dedicated server with a separate client: login, relog, death and respawn, dimension change
and `/reload` keep mana, costs and tags in sync.

- The server config is sent to clients on login and on every change; datapack costs and tags are sent with the
  datapack sync.
- **Client and server need the same RunelessRPG version.** The network protocol has a version number; a client with a
  different protocol cannot join. Without Curios API, 0.4.0 to 0.6.0 use the same protocol; with Curios API, the same version
  (0.5.0 or 0.6.0) is needed on both sides.
- Per-player data on the server is removed when the player logs out.
