# Welcome to the Coffee Brew Overwork Wiki

**Coffee Brew Overwork** is a Vanilla+ Fabric mod for **Minecraft 26.4** that adds wild Jungle Coffee Bushes, roasted coffee beans, a deep 3-stage cumulative Brewing Stand alchemy system, the **Insomnia** status effect, and caffeinated **Villager Overwork** restocking.

> **Links:** [Modrinth](https://modrinth.com/mod/coffee-brew-overwork) · [GitHub Repo](https://github.com/MiguelDP4/coffee-brew-overwork) · [Releases](https://github.com/MiguelDP4/coffee-brew-overwork/releases) · [Issue Tracker](https://github.com/MiguelDP4/coffee-brew-overwork/issues)

---

## Core Loop (Jungle → Roast → Brew → Overwork)

1. **Forage in Jungles:** Find wild **Coffee Bushes** growing naturally in `Jungle`, `Sparse Jungle`, and `Bamboo Jungle` biomes.
   - 4 distinct growth stages: `Sprout` → `White Coffee Blossoms` → `Ripening Berries` → `Ruby Coffee Cherries`.
   - Slows entities walking through it **without dealing damage**.
   - Right-click when mature to harvest **Coffee Berries** (replantable on grass/dirt/podzol/moss and Bone Meal compatible).
2. **Roast Your Beans:** Cook **Coffee Berries** in a **Campfire** (normal or soul), **Smoker**, or **Furnace** to obtain **Roasted Coffee Beans**.
3. **Brew & Upgrade in 3 Stages:** Brew `Water Bottles` with `Roasted Coffee Beans` in a **Brewing Stand** across 3 progressive tiers (**Mild** → **Medium** → **Strong**), choosing **Glowstone Dust** (more Speed, half duration) or **Redstone Dust** (`× 8/3` duration) once per stage, and optionally turning any brew into **Splash Coffee** with **Gunpowder**.
4. **Caffeinate Yourself or Your Villagers:** Drink coffee for up to **Speed VI** or **23:55** of Speed + **Insomnia**, or hand/splash it onto Villagers to keep them awake and continuously restocking at their workstations without affecting trade prices.

---

## Installation & Compatibility

- **Minecraft:** `26.4`
- **Mod Loader:** Fabric Loader `>= 0.20.1`
- **Required:** [Fabric API](https://modrinth.com/mod/fabric-api)
- **Multiplayer:** Required on both client and server.
- **[Stack Control](https://modrinth.com/mod/stack-control) Compatible:** All Coffee Bottles and Splash Coffees inherit from `PotionItem` / `SplashPotionItem` (`stacksTo(1)`), automatically grouping under the `potions` category.
- **Bilingual (EN / ES):** Full `en_us`, `es_es`, and `es_mx` translations.

---

## Wiki Pages

- **[[Coffee Brewing and Upgrades|Coffee-Brewing-and-Upgrades]]** — Full roasting & Brewing Stand recipes, cumulative Glowstone/Redstone math, example builds (Speed VI & 23:55 Marathon Brew), and Splash Coffee.
- **[[Villager Overwork and Insomnia|Villager-Overwork-and-Insomnia]]** — How Insomnia works on players and villagers, Witch-style drinking animation, Splash Coffee in trading halls, and zero-price-impact restocking.
