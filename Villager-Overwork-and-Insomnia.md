# Villager Overwork & Insomnia

## The `Insomnia` Status Effect

Every sip or splash of Coffee applies **Speed** alongside the custom **Insomnia** status effect for the exact same duration:

- **On Players:** While **Insomnia** is active, attempting to sleep in a bed is blocked with an action-bar message (*"You may not rest now, you have insomnia"*). Drinking a **Milk Bucket** clears both Speed and Insomnia like any vanilla effect.
- **On Villagers:** While **Insomnia** is active, villagers cannot enter beds (and immediately wake up if given coffee while sleeping).

---

## Caffeinating Villagers

### Method 1 — Handing a Coffee Bottle (Single Villager)
1. Hold any drinkable Coffee Bottle (`Mild`, `Medium`, or `Strong` — including Glowstone/Redstone-enhanced bottles) and **right-click** an adult villager.
2. If the villager does **not** currently have **Insomnia**:
   - The villager raises its nose and drinks the bottle with a **Witch-style drinking animation** and sound (`1.6s`).
   - Upon finishing, an empty **Glass Bottle** drops on the ground and the villager receives the exact **Speed** level and **Insomnia** duration stored in that bottle.
3. If the villager **already has Insomnia**:
   - The villager shakes its head and refuses the bottle — villagers cannot drink another coffee until their Insomnia wears off.

### Method 2 — Throwing Splash Coffee (Multiple Villagers / Trading Halls)
- Brew any Coffee Bottle with **Gunpowder** to create **Splash Coffee**.
- Throw it at one or more villagers to immediately apply **Speed** + **Insomnia** (scaled by splash distance, just like vanilla Splash Potions) and activate their **Overwork Restock** mode without waiting for a drinking animation.

---

## How Overwork Restocking Works

While an employed villager (with a claimed workstation in the same dimension) has **Insomnia**:

1. **Immediate First Restock:** As soon as coffee takes effect, the villager walks briskly to its workstation and immediately restocks all offers (even at night or after hitting vanilla's 2-restocks-per-day limit).
2. **Continuous Restocking:** Whenever any trade sells out (`isOutOfStock`) while **Insomnia** is still active, the villager immediately heads back to its workstation and restocks again.
3. **Zero Price Impact:** Overwork restocking resets trade uses cleanly **without running vanilla demand inflation/deflation**, so coffee never raises or lowers villager prices.
