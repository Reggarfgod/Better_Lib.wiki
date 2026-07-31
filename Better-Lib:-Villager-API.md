Here is the updated wiki with the standard asset path requirements for localization and textures added.

---

# Better Lib: Villager API Documentation

Welcome to the Better Lib Villager API wiki! Better Lib is a core library designed for Better Mods and Config. It features a tiny, fluent wrapper to handle the boilerplate of registering villager professions, Points of Interest (POIs), and trades.

This API allows you to write your villager code once in your `common/` module, and it will work unchanged across Fabric, Forge, and NeoForge.

---

## System Requirements

* **Minecraft Version:** 1.21.1


* **Java Version:** 21


* **Supported Loaders:** Fabric, Forge, and NeoForge



---

## 1. Initialization

To get started, instantiate `SimpleVillagerLib` in your common mod initialization code.

```java
public static final SimpleVillagerLib VILLAGERS = new SimpleVillagerLib(Better_lib.MODID);

```

---

## 2. Creating a Profession

You can define a new profession using the `VillagerProfessionBuilder`, which is obtained by calling `profession("name")` on your library instance.

Here are the available configuration methods for a profession builder:

* `workstation(Supplier<Block>)`: Sets the block used as the job site (Required).


* `maxVillagers(int)`: Sets the maximum concurrent villagers that can claim the workstation (Defaults to 1).


* `searchRange(int)`: Sets the search radius in blocks for the workstation (Defaults to 1).


* `workSound(SoundEvent)`: Sets the sound played while the villager works (Defaults to `VILLAGER_WORK_ARMORER`).


* `enabledIf(BooleanSupplier)`: Gates the profession and its trades behind a condition, like a config flag (Defaults to always enabled).


* `trade(int level, SimpleTrade trade)`: Adds a specific trade to a designated villager level (1 = novice to 5 = master).



Once configured, you must call `.register()` on the builder to finalize the POI, profession, and trades.

---

## 3. Creating Trades

Trades are built using the `SimpleTrade` class, which offers a fluent API that replaces loader-specific implementations (like Forge's `BasicItemListing`) so it behaves identically on all platforms.

Here are the available configuration methods for a trade:

* `cost(ItemLike, int)`: The primary item the villager charges the player (Required).


* `cost2(ItemLike, int)`: An optional secondary cost item.


* `result(ItemLike, int)`: The item the player receives (Required).


* `maxTrades(int)`: The number of times the trade can be used before the villager needs to restock (Defaults to 5).


* `xp(int)`: The experience awarded to the villager per trade (Defaults to 5).


* `priceMultiplier(float)`: The demand-based price growth rate (Defaults to 0.05f).



---

## 4. Finalizing Registration

After defining all your professions and calling `.register()` on each builder, you must call `VILLAGERS.register()` once at the end of your common initialization method. This flushes deferred registries on Forge/NeoForge and acts as a no-op on Fabric, where registration happens immediately.

---

## 5. Assets (Language & Textures)

When registering custom villager professions across these loaders, you will also need to provide the corresponding localization strings and texture overlays in your mod's `src/main/resources` directory.

### Language (Localization) Paths

Define the translation key for your profession inside your language JSON file.

* **File Path:** `src/main/resources/assets/<modid>/lang/en_us.json`
* **JSON Format:**

```json
{
  "entity.minecraft.villager.<modid>.<profession_name>": "Your Custom Trader"
}

```

### Texture Paths

You must provide the clothing overlay texture for both standard villagers and zombie villagers so the game knows what they should wear when they claim your custom workstation.

* **Standard Villager Texture:**
`src/main/resources/assets/<modid>/textures/entity/villager/profession/<profession_name>.png`
* **Zombie Villager Texture:**
`src/main/resources/assets/<modid>/textures/entity/zombie_villager/profession/<profession_name>.png`

> **Note:** Replace `<modid>` with your mod's ID (e.g., `better_lib`) and `<profession_name>` with the exact string name you passed into `VILLAGERS.profession("name")`.
> 
> 

---

## Complete Example

Here is a complete setup example for a custom "Ore Trader":

```java
import com.reggarf.mods.better_lib.Better_lib;
import com.reggarf.mods.better_lib.villagers.SimpleTrade;
import com.reggarf.mods.better_lib.villagers.SimpleVillagerLib;
import net.minecraft.sounds.SoundEvents;
import net.minecraft.world.item.Items;
import net.minecraft.world.level.block.Blocks;

public class ModOreTrader {
    public static final SimpleVillagerLib VILLAGERS = new SimpleVillagerLib(Better_lib.MODID);

    public static void register() {
        VILLAGERS.profession("ore_trader")
                .workstation(() -> Blocks.REDSTONE_LAMP)
                .maxVillagers(1)
                .searchRange(1)
                .workSound(SoundEvents.VILLAGER_WORK_TOOLSMITH)
                .enabledIf(() -> true)
                
                // Level 1 Trade (Single Cost)
                .trade(1, SimpleTrade.create()
                        .cost(Items.EMERALD, 5)
                        .result(Items.IRON_INGOT, 6)
                        .maxTrades(12).xp(2).priceMultiplier(0.05f))
                        
                // Level 1 Trade (Two Costs)
                .trade(1, SimpleTrade.create()
                        .cost(Items.EMERALD, 3)
                        .cost2(Items.COBBLESTONE, 32)
                        .result(Items.RAW_IRON, 6)
                        .maxTrades(12).xp(2).priceMultiplier(0.05f))
                        
                .register();

        // Finalize all configured villagers
        VILLAGERS.register();
    }
}

```