# API and events

RunelessRPG has a small API for other mods and scripts: one class with static methods (`RunelessApi`) and two events on
the NeoForge event bus. Everything is in the package `com.drehverschluss.runelessrpg.api`. HUD mods find everything for
their own mana display under [For HUD mods](#for-hud-mods). Mods with their own mana system find the experimental API for a shared pool under
[Other mana systems](#other-mana-systems).

## RunelessApi

Reading works on both sides (on the client: the values of the local player last sent by the server). Changing mana only
works on the logical server; every change is clamped to 0 … max mana, sent to the client and reported as a
`ManaChangeEvent` with reason `API`.

| Method | Side | Returns / effect |
|---|---|---|
| `getMana(Player)` | both | Current mana (may be negative after casting in a debt mode) |
| `getMaxMana(Player)` | both | Value of `runelessrpg:max_mana` (never negative), or the maximum of another mod's [storage](#mana-storage) |
| `getManaRegen(Player)` | both | Value of `runelessrpg:mana_regen` in mana per second (may be negative) |
| `setMana(ServerPlayer, double)` | server | Sets the mana |
| `addMana(ServerPlayer, double)` | server | Adds mana (negative amounts remove it) |
| `trySpend(ServerPlayer, double)` | server | Removes the amount if the player has at least that much; `true` if spent (always `true` for amounts ≤ 0), `false` and no change otherwise |
| `getCategory(Player, Holder<Spell>)` | both | `ManaCategory` of the spell (`NONE` = Spell Engine costs apply) |
| `getBaseCost(Player, Holder<Spell>)` | both | `OptionalDouble`: base cost (tier table × multiplier, or the datapack value); empty for `NONE` and `FREE` |
| `getCost(Player, Holder<Spell>)` | both | `OptionalDouble`: final cost for this player after `ManaCostEvent` (total for a full channel); creative players get the regular value |
| `getOverchargeBonus(Player, Holder<Spell>)` | both | Damage / healing multiplier from Overcharge for this spell right now (1.0 = none) |
| `isChanneled(Holder<Spell>)` | both | `true` for channeled spells |
| `getCostPerChannelTick(Player, Holder<Spell>)` | both | `OptionalDouble`: cost of one channel tick; empty if not channeled or free |

`ManaCategory`: `NONE`, `FREE`, `SPELL`, `CLASS_SKILL`, `WEAPON_SKILL`, `ITEM_ABILITY`.

## ManaCostEvent

Fired every time RunelessRPG calculates the mana cost of a spell for a player, after base cost, Mana Cost (with its
floor) and Overcharge. Listeners can change the final cost.

| Method | Meaning |
|---|---|
| `getPlayer()` | The casting player (client or server instance) |
| `getSpell()` | The spell (`Holder<Spell>`) |
| `getCategory()` | The resolved `ManaCategory` |
| `getBaseCost()` | Base cost before player attributes |
| `getCost()` / `setCost(double)` | Final cost; negative values become 0 |

- **Fired on both logical sides.** The client calculates costs itself for the cast check, the "missing mana" message
  and the tooltip (every frame while a tooltip is open). A listener must return the same result on client and server
  and should be cheap.
- Only fired for spells that cost mana (not for `NONE` and `FREE`).
- For channeled spells the cost is the total for the full channel.

## ManaChangeEvent

Fired on the logical server after a player's mana actually changed. Informational, not cancelable.

| Method | Meaning |
|---|---|
| `getPlayer()` | The player |
| `getOldMana()` | Mana before the change |
| `getNewMana()` | Mana after the change (may be negative in a debt mode or with Borrowed Power) |
| `getReason()` | Why it changed |

| Reason | Cause |
|---|---|
| `REGEN` | Regeneration (also negative). Reported in steps of at least 0.05 mana, or when the pool becomes full or empty; `getOldMana()` is then the value of the previous report |
| `COMMAND` | `/runelessrpg mana` |
| `API` | Another mod through `RunelessApi` |
| `RESPAWN` | Refill after respawning |
| `CLAMP` | Lowered to a smaller maximum (gear taken off) |
| `SPELL` | Paid for a spell, also every tick of a channeled spell |
| `LEECH` | Mana Leech |
| `SPELL_LEECH` | Spell Mana Leech |
| `POTION` | Mana Restoration (potion, splash, lingering cloud, tipped arrow) |
| `ORB` | A [mana orb](Mana-Orbs) was picked up (since 0.3.0) |
| `EXTERNAL` | A change through another mod's mana system: a compatibility mod or another mod's storage, see [Other mana systems](#other-mana-systems) (since 0.4.0). Changes the storage makes itself are reported in the same steps as `REGEN` |
| `RELIC` | A relic gave mana: the [Echoing Bell](Relics#echoing-bell) after a hit, only with Curios API (since 0.6.0). Pays debt first, never above the maximum |

## Java example

Declare RunelessRPG as an optional dependency and compile against its jar (`compileOnly`).

```java
import com.drehverschluss.runelessrpg.api.ManaChangeEvent;
import com.drehverschluss.runelessrpg.api.ManaCostEvent;
import com.drehverschluss.runelessrpg.api.RunelessApi;
import net.minecraft.resources.ResourceLocation;
import net.neoforged.neoforge.common.NeoForge;

public final class MyManaCompat {
    private static final ResourceLocation FIREBALL = ResourceLocation.parse("wizards:fireball");

    public static void init() {
        // Fireball costs half. Runs on client and server: only use data both sides know.
        NeoForge.EVENT_BUS.addListener((ManaCostEvent event) -> {
            if (event.getSpell().is(FIREBALL)) {
                event.setCost(event.getCost() * 0.5);
            }
        });
        // Server only
        NeoForge.EVENT_BUS.addListener((ManaChangeEvent event) -> {
            if (event.getReason() == ManaChangeEvent.Reason.SPELL && event.getNewMana() < 0) {
                // the player is in debt now
            }
        });
    }

    // Somewhere on the server
    static void reward(net.minecraft.server.level.ServerPlayer player) {
        RunelessApi.addMana(player, 5.0);
    }
}
```

## KubeJS example

KubeJS for 1.21.1 (2101) listens to NeoForge events with `NativeEvents.onEvent(Class, handler)`. `ManaCostEvent`
must run on both sides, so it belongs into `startup_scripts`; `ManaChangeEvent` only fires on the server.

`kubejs/startup_scripts/runelessrpg.js`

```js
const ManaCostEvent = Java.loadClass('com.drehverschluss.runelessrpg.api.ManaCostEvent')

NativeEvents.onEvent(ManaCostEvent, event => {
  // Weapon skills cost nothing while the player is in the Nether
  if (event.getCategory().name() == 'WEAPON_SKILL'
      && String(event.getPlayer().getLevel().getDimension()) == 'minecraft:the_nether') {
    event.setCost(0)
  }
})
```

`kubejs/server_scripts/runelessrpg.js`

```js
const ManaChangeEvent = Java.loadClass('com.drehverschluss.runelessrpg.api.ManaChangeEvent')
const RunelessApi = Java.loadClass('com.drehverschluss.runelessrpg.api.RunelessApi')

NativeEvents.onEvent(ManaChangeEvent, event => {
  if (event.getReason().name() == 'POTION') {
    event.getPlayer().tell(`Mana: ${event.getNewMana().toFixed(1)} / ${RunelessApi.getMaxMana(event.getPlayer())}`)
  }
})
```

Both examples were tested with KubeJS 2101.7.2 (Rhino 2101.2.8):

- Use KubeJS's own helpers on Minecraft objects, e.g. `getLevel().getDimension()`. In KubeJS `level` is a property,
  so the vanilla call `player.level()` fails with "It is not a function".
- An error inside a `ManaCostEvent` handler is thrown into the cost calculation, so the spell cast or the
  `/runelessrpg cost` command fails with it. Test new handlers with `/runelessrpg cost <spell>`.
- The `ManaChangeEvent` handler in `server_scripts` survives `/reload` and fires once afterwards (not twice).
  Changes to `startup_scripts` need a game restart.

## Other mana systems

> **Experimental (since 0.4.0).** This part of the API may still change in later versions. Without a mod that uses
> it, RunelessRPG behaves exactly as before.

A mod with its own mana system (or a compatibility mod for one) can share one mana pool with RunelessRPG: Spell Engine
spells, potions, orbs and leech then use the same mana as the other mod's spells. All amounts in this API are in
**RunelessRPG mana**; a mod that counts in another unit converts them itself.

I use this API myself in [RunelessRPG Mana Bridge](https://www.curseforge.com/minecraft/mc-mods/runelessrpg-mana-bridge), which shares one mana pool with Iron's Spells 'n Spellbooks and Ars Nouveau ([GitHub](https://github.com/Drehverschluss/RunelessRPG-Mana-Bridge), [wiki](https://github.com/Drehverschluss/RunelessRPG-Mana-Bridge/wiki)).

### Mana storage

`ManaStorage` is where the pool is kept. Exactly one storage is active; without a call it is RunelessRPG's built-in one
(id `runelessrpg:builtin`, a saved value on the player). Everything in RunelessRPG reads and writes mana through it.

| Method | Meaning |
|---|---|
| `id()` | An id for logs, e.g. `mymod:mana` |
| `getMana(ServerPlayer)` / `getMaxMana(ServerPlayer)` | Current and maximum mana, in RunelessRPG mana |
| `setMana(ServerPlayer, double)` | Sets the mana; the storage may clamp or round, RunelessRPG reads it back |
| `canGoNegative()` | Default `false`: RunelessRPG keeps the debt in its own account (below) |
| `regeneratesItself()` | Default `true`: RunelessRPG only adds `bonusRegenPerSecond` every tick |
| `handlesLifecycle()` | Default `true`: no first fill, no refill after respawn and no clamp to the maximum by RunelessRPG |
| `bonusRegenPerSecond(ServerPlayer)` | Default: the part of `runelessrpg:mana_regen` above its base value (enchantments, affixes, other mods' modifiers) |

| Method in `RunelessApi` | Side | Effect |
|---|---|---|
| `setStorage(ManaStorage)` | server | Makes the storage active. Online players keep their mana and debt: the value is read from the old storage and written into the new one (at most its maximum) |
| `resetStorage()` | server | Back to the built-in storage, with the same transfer |
| `getStorage()` | server | The active storage |
| `getDebt(ServerPlayer)` | server | The debt account (positive, 0 without debt) |

- The storage is **server only**. RunelessRPG asks it every server tick, so `getMana` and `getMaxMana` must be cheap.
  Changes RunelessRPG did not make (the storage's own regeneration, its potions) are reported as `EXTERNAL` and sent to
  the client in the same steps as regeneration. With another storage the client also gets its maximum, so the bar,
  Spell Engine's cast check on the client and the green/red cost line use it.
- **Regeneration:** with `regeneratesItself() = true` the base value of `runelessrpg:mana_regen` is not paid in, the
  storage brings its own. Negative values never take the mana below 0 or deepen a debt.
- **Base values:** `baseMaxMana` and `baseManaRegen` are still set on the attributes, but the maximum comes from the
  storage.
- `setStorage` can be called again at any time, e.g. after the config of your mod was reloaded. Players who are offline
  during a switch keep the values of each storage; a debt in the account is taken over by a storage that can go below 0
  when they log in.

### Debt account

A storage that cannot go below 0 gets a debt account in RunelessRPG, so `DEBT`, `DEBT_LIMIT` and Borrowed Power keep
working:

- The mana RunelessRPG reports is **storage − debt**. Going into debt sets the storage to 0 and puts the rest into the
  account.
- Everything RunelessRPG adds (potions, orbs, leech, commands, API) pays the debt first. What comes into the storage
  otherwise (its own regeneration, its potions) is taken out every tick until the account is empty, so the storage
  stays at 0 while there is debt.
- Limits (`maxDebtPercent`, Borrowed Power −50 %) use the maximum of the storage; the Borrowed Power backlash uses the
  debt. Death clears the account, logging out keeps it.

### Paying for other spells

| Method | Side | Returns / effect |
|---|---|---|
| `getCostMultiplier(Player)` | both | `max(floor, runelessrpg:mana_cost)` with Spell Infinity on the main hand item, without Overcharge |
| `canAfford(Player, amount, allowDebt)` | both | With `allowDebt`: the rules of Spell Engine spells (`manaMode`, `maxDebtPercent` of the amount, Borrowed Power). Without: the full amount is needed. Creative players with `creativeFreeCasting` can always pay |
| `getMissingMana(Player, amount, allowDebt)` | both | How much `canAfford` is missing (0 if affordable) |
| `spend(ServerPlayer, amount, allowDebt)` | server | Pays if `canAfford` allows it, reason `EXTERNAL`; `false` and no change otherwise; creative pays nothing |
| `giveMana(ServerPlayer, amount, Reason)` | server | Pays debt first, never above the maximum |
| `takeMana(ServerPlayer, amount, Reason)` | server | Down to 0 at most, never into debt |
| `signalInsufficientMana(ServerPlayer, missing)` | server | Red flash of RunelessRPG's bar and `ManaInsufficientEvent` on the client, without Spell Engine's message |

Since 0.5.0, with Curios API: `canAfford`, `getMissingMana` and `spend` include the set bonus
[Bloodprice](Jewelry-and-Sets#bloodprice), with and without `allowDebt`. Every successful `spend` with an amount above 0 counts as one cast for
the set bonus [Ascendant](Jewelry-and-Sets#ascendant); calls exactly 10 ticks apart with the same price count as one continuous spell.

```java
// In your spell's check and cast (without Overcharge; see the next section for the variant with it)
double cost = myCost * RunelessApi.getCostMultiplier(player);
if (!RunelessApi.canAfford(player, cost, true)) {
    RunelessApi.signalInsufficientMana(player, RunelessApi.getMissingMana(player, cost, true));
    return false;
}
RunelessApi.spend(player, cost, true);
```

### Overcharge for other spells

> **Experimental (since 0.4.1).** Without a mod that uses these methods, nothing changes in game.

With these methods another mod's spells can use `runelessrpg:overcharge` by the same rules as Spell Engine spells (see [Overcharge and leech](Overcharge-and-Leech)): the spell costs more and deals more damage and healing. RunelessRPG only provides the values; your mod applies them to its own costs, damage and healing.

| Method in `RunelessApi` | Side | Returns / effect |
|---|---|---|
| `getOverchargeCostFactor(Player)` | both | `1 + overcharge`, the factor Spell Engine spells pay |
| `getCostMultiplierWithOvercharge(Player)` | both | `getCostMultiplier(player) × getOverchargeCostFactor(player)`: the floor of `mana_cost` first, Overcharge after it |
| `getOverchargeBonus(Player)` | both | `1 + overcharge × overchargeDamageFactor` for damage and healing, without a Spell Engine spell (1.0 = none) |
| `getOverchargeDamageFactor(Level)` | both | `overchargeDamageFactor` (on the client the value the server sent) |
| `overchargeAffectsHealing(Level)` | both | `overchargeAffectsHealing` (on the client the value the server sent) |
| `overchargeAffectsSummons()` | server | `overchargeAffectsSummons`; the client does not get this setting |
| `getOverchargeSnapshot(Entity)` | server | The multiplier a summon or zone was created with, empty if it has none; saved with the entity, never sent to clients |
| `setOverchargeSnapshot(Entity, double)` | server | Stores that multiplier (1.0 = none, negative values become 0, NaN and infinity throw) |

- `getOverchargeBonus(Player, Holder<Spell>)` for Spell Engine spells is unchanged.
- Apply the bonus only to spells the player paid with mana, and to healing only with `overchargeAffectsHealing`. Creative players pay nothing but get the bonus, like with Spell Engine spells.
- **Summons and zones:** store a snapshot when they are created and use it for their hits as long as they live, so swapping gear afterwards changes nothing. Use it only with `overchargeAffectsSummons`. Projectiles use the current bonus when they hit; damage over time and status effects get no bonus.

```java
// Cost: a spell of 4 mana with mana_cost 0.3 and overcharge 0.2 costs 4 x 0.5 x 1.2 = 2.4
double cost = myCost * RunelessApi.getCostMultiplierWithOvercharge(player);
if (RunelessApi.spend(player, cost, true)) {
    double bonus = RunelessApi.getOverchargeBonus(player);
    float damage = (float) (myDamage * bonus);
    float healing = (float) (RunelessApi.overchargeAffectsHealing(player.level()) ? myHealing * bonus : myHealing);
    // a summon created by this spell keeps the bonus it was paid with
    RunelessApi.setOverchargeSnapshot(mySummon, bonus);
}

// Later, when the summon hits
double summonBonus = RunelessApi.overchargeAffectsSummons()
        ? RunelessApi.getOverchargeSnapshot(mySummon).orElse(1.0) : 1.0;
```

### Bonuses by operation

`getManaBonus(Player, String... excludedNamespaces)` returns a `ManaBonus` with one `Part` for `runelessrpg:max_mana`
and one for `runelessrpg:mana_regen`: `addValue` (sum of `ADD_VALUE`), `addMultipliedBase` (sum of
`ADD_MULTIPLIED_BASE`, 0.1 = +10 %) and `multiplyTotal` (product of `1 + amount` of `ADD_MULTIPLIED_TOTAL`). The base
value is not included. Modifiers whose id has one of the given namespaces are left out, e.g. your own bridge modifiers:

```java
ManaBonus bonus = RunelessApi.getManaBonus(player, "mymod");
double myMax = bonus.maxMana().applyTo(myBaseMax / unit) * unit;
```

### Spell Mana Leech for other spells

`registerSpellHitPredicate(SpellHitPredicate)` lets your mod mark direct hits of its spells. RunelessRPG asks the
predicates on the server for damage a player deals that is not a Spell Engine hit. For hits that pass, all rules of
[Spell Mana Leech](Overcharge-and-Leech) apply unchanged (attribute, fewer mana for further targets in the same tick
with the same counter as Spell Engine hits, cap at the target's health and absorption, `#runelessrpg:no_mana_leech`,
reason `SPELL_LEECH`). Such hits never count for weapon Mana Leech. An exception in a predicate is logged once and the
hit counts as not direct.

```java
RunelessApi.registerSpellHitPredicate((source, target, player) ->
        source.getDirectEntity() instanceof MySpellProjectile || source.is(MyDamageTypes.MY_SPELL) && source.getDirectEntity() == player);
```

Count only spells the player cast himself, directly: projectiles, instant hits, channel ticks. Not damage over time,
lasting zones or summons.

### Display factor

On the client, `setDisplayFactor(double)` (default 1) shows mana amounts in another unit, e.g. 5 if your mod's bar
counts 100 where RunelessRPG counts 20. It multiplies:

- the number at RunelessRPG's bar and its hover tooltip,
- the mana line in spell tooltips,
- flat values of `max_mana` and `mana_regen` in attribute tooltips, also in mods that use the attribute's own text
  (e.g. Gearscope). With factor 5, armor with +25 Max Mana and +0.25/s shows "+125" and "+1.25/s".

Percent values, potion texts, commands and the cost report stay in RunelessRPG mana. `getDisplayFactor()` returns the
current value.

### ManaInsufficientEvent

Fired on the NeoForge event bus on the **client only** every time RunelessRPG signals "not enough mana" (the red flash
of its bar), also when the flash is off in the client config: the client's own cast check (`Source.CLIENT`), a cast or
channel rejected by the server, or `signalInsufficientMana` (`Source.SERVER`). `getMissingMana()` is the missing amount
in RunelessRPG mana (for spells: the cost of this step minus the mana and the allowed debt; in the `DEBT` mode the
current debt). A mod with its own mana bar can use it to give the same signal.

### Dependency for mana systems

Declare RunelessRPG as an optional dependency with a lower bound of `0.4.0` (`0.4.1` if you use the Overcharge methods) and only touch these classes when
`ModList.get().isLoaded("runelessrpg")` is true.

## For HUD mods

A HUD mod can show RunelessRPG's mana in its own bar and turn RunelessRPG's display off. Everything needed is in the
public API; no internal class is required.

### Reading the values

On the client, use `RunelessApi` with the local player (`Minecraft.getInstance().player`):

| Value | Call | Note |
|---|---|---|
| Current mana | `RunelessApi.getMana(player)` | Updated by the server; can be **negative** (see below) |
| Max mana | `RunelessApi.getMaxMana(player)` | Synced attribute `runelessrpg:max_mana` (or the maximum of another mod's storage, sent by the server); can be 0 |
| Regeneration | `RunelessApi.getManaRegen(player)` | Mana per second; can be negative |
| Cost of a spell | `RunelessApi.getCost(player, spell)` | `OptionalDouble`, empty for spells that cost no mana |

- The values are only kept for the **local player**. For other players the client has no mana value (`getMana`
  returns their max mana).
- The server sends the mana on login, respawn, dimension change and after every change, so the values are correct
  right after these.
- Do not use classes outside `com.drehverschluss.runelessrpg.api` (for example `ClientManaState` or `ManaManager`).
  They are internal and can change in any update.

### Negative mana

Mana can go below 0 with `manaMode = DEBT` or `DEBT_LIMIT` (server config) and with the potion Borrowed Power
(default down to −50 % of max mana).
Clamp the fill, e.g. `Math.clamp(mana / max, 0, 1)` with a check for `max <= 0`, and show the debt in another way
if you want (RunelessRPG draws it in `debtColor`).

`max(0, -getMana(player))` is always the whole debt. This is also true when another mod's [storage](#mana-storage) keeps the pool and cannot go below 0: the server sends the client the storage minus the [debt account](#debt-account).

> **Experimental (since 0.4.3).** The following methods may still change in later versions.

| Method in `RunelessApi` | Side | Returns |
|---|---|---|
| `isBorrowedPowerActive(Player)` | both | `true` while the player has Borrowed Power |
| `allowsDebt(Player)` | both | `true` if paying for spells can take the mana below 0 (`manaMode` `DEBT` or `DEBT_LIMIT`, or Borrowed Power) |
| `getDebtLimit(Player)` | both | How far below 0 the mana may go, independent of a single spell, as a positive amount of RunelessRPG mana |

On the client they work for the local player, with the settings the server sent. Values of `getDebtLimit`:

| `manaMode` | Without Borrowed Power | With Borrowed Power |
|---|---|---|
| `FULL_COST` | 0 | `borrowedPowerDebtPercent` % of max mana |
| `DEBT_LIMIT` | 0 (see below) | `borrowedPowerDebtPercent` % of max mana |
| `DEBT` | `Double.POSITIVE_INFINITY` (no limit) | `borrowedPowerDebtPercent` % of max mana |

- In `DEBT_LIMIT` the limit is `maxDebtPercent` % of the cost of the spell being cast, so there is no value without a spell. For a certain amount use `canAfford` and `getMissingMana` ([Paying for other spells](#paying-for-other-spells)).
- The debt can be larger than this value: in `DEBT` a cast with any mana above 0 is always allowed (also with Borrowed Power), an expensive spell in `DEBT_LIMIT` can go deeper, and a debt stays when Borrowed Power ends. Clamp your display and check for infinity and 0 before dividing:

```java
double debt = Math.max(0.0, -RunelessApi.getMana(player));
double limit = RunelessApi.getDebtLimit(player);
// no usable limit: show the debt relative to max mana instead
double scale = limit > 0.0 && Double.isFinite(limit) ? limit : RunelessApi.getMaxMana(player);
double debtFill = scale > 0.0 ? Math.min(1.0, debt / scale) : 0.0;
```

### Replacing RunelessRPG's display

> **Experimental (since 0.4.3).** These methods may still change in later versions. Without a mod that calls them nothing changes in game.

| Method in `RunelessApi` | Side | Effect |
|---|---|---|
| `setExternalManaDisplay(@Nullable String modId)` | client | Your mod shows the mana: RunelessRPG's own display is off. `null` gives it back |
| `getExternalManaDisplay()` | client | The mod id that was set, or `null` |

```java
// Client only, e.g. in your client setup and whenever the player turns your mana display on or off
static void updateManaDisplay(boolean myManaDisplayIsOn) {
    if (myManaDisplayIsOn) {
        RunelessApi.setExternalManaDisplay("myhud");
    } else if ("myhud".equals(RunelessApi.getExternalManaDisplay())) {
        RunelessApi.setExternalManaDisplay(null);
    }
}
```

- While an id is set, RunelessRPG draws neither its bar nor its number and shows no tooltip at their place. The layout editor still opens, but only says which mod provides the display (the name of the mod, or the id if no such mod is loaded).
- The player's settings (position, style, visible) are not touched. With `null` everything is back as before, without a restart.
- You can call it at any time. The last call wins, so only give the display back if it is still yours. The id is kept until it is changed or the game is closed, also when the player changes servers. Calls on a dedicated server are ignored.
- Unchanged: `ManaInsufficientEvent` (use it for your own flash), Spell Engine's "Missing Mana" message, the [display factor](#display-factor), and the mana in spell and potion tooltips.
- With RunelessRPG Mana Bridge, its settings `manaDisplay` and `showRunelessBarOnDebt` then only matter for the bars of other mods: RunelessRPG's bar stays off, also in debt.

### Hiding only the layers (before 0.4.3)

RunelessRPG 0.4.2 and older do not have these methods. There you can cancel the two GUI layers RunelessRPG draws its display in:

| Layer | Position | Draws |
|---|---|---|
| `runelessrpg:mana_bar_behind` | Below `minecraft:hotbar` | The bar, when it is drawn behind the hotbar and Miki's HUD (default) |
| `runelessrpg:mana_bar_front` | Above `mikis_hud:stats` (with Miki's HUD) or above `minecraft:hotbar` | The bar, when it is drawn in front, and always the mana number |

Cancel **both** layers to hide the display:

```java
import net.minecraft.resources.ResourceLocation;
import net.neoforged.neoforge.client.event.RenderGuiLayerEvent;
import net.neoforged.neoforge.common.NeoForge;

public final class HideRunelessHud {
    private static final ResourceLocation BEHIND = ResourceLocation.fromNamespaceAndPath("runelessrpg", "mana_bar_behind");
    private static final ResourceLocation FRONT = ResourceLocation.fromNamespaceAndPath("runelessrpg", "mana_bar_front");

    // Client only, e.g. from your client setup when ModList.get().isLoaded("runelessrpg")
    public static void init() {
        NeoForge.EVENT_BUS.addListener((RenderGuiLayerEvent.Pre event) -> {
            if (event.getName().equals(BEHIND) || event.getName().equals(FRONT)) {
                event.setCanceled(true);
            }
        });
    }
}
```

- The hover tooltip ([Mana HUD](Mana-HUD#tooltip)) is drawn by a screen event, not by these layers, so it can still
  appear when the mouse is over the hidden display with the chat open. Players can switch everything off, tooltip
  included, with `visible = false` in both `[hud]` and `[text]` of the client config (or right click on both elements
  in the layout editor).
- The flash on missing mana is part of the layers and is hidden with them.

### Dependency

Declare RunelessRPG as an optional client dependency (`type = "optional"`, `side = "CLIENT"` or `"BOTH"`), compile
against its jar (`compileOnly`) and only touch RunelessRPG classes when `ModList.get().isLoaded("runelessrpg")` is
true. The API exists since RunelessRPG 0.1.0.

For `setExternalManaDisplay` and the debt methods use a lower bound of `0.4.3`, or check the version of the loaded mod before you call them.
