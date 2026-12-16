# Coffee Brewing & Cumulative Upgrades

## Step 1 — Roasting Coffee Berries

Roast **Coffee Berries** into **Roasted Coffee Beans** using any of the following:

| Workstation | Cook Time | XP |
| :--- | :---: | :---: |
| **Campfire / Soul Campfire** | `30s` (600 ticks) | `0.35` |
| **Smoker** | `5s` (100 ticks) | `0.35` |
| **Furnace** | `10s` (200 ticks) | `0.35` |

---

## Step 2 — Base 3-Stage Progression (Brewing Stand)

Every stage adds **`+1` Speed level** and **`+50s` duration** (2 in-game hours) to both **Speed** and **Insomnia**:

| Stage | Input Bottle | Reagent | Output | Base Speed | Base Duration |
| :---: | :--- | :--- | :--- | :---: | :---: |
| **1** | `Water Bottle` | `Roasted Coffee Bean` | **Mild Coffee** | `Speed I` | `0:50` (2h) |
| **2** | `Mild Coffee` | `Roasted Coffee Bean` | **Medium Coffee** | `Speed II` | `1:40` (4h) |
| **3** | `Medium Coffee` | `Roasted Coffee Bean` | **Strong Coffee** | `Speed III` | `2:30` (6h) |

---

## Step 3 — Per-Stage Modifiers (`Glowstone` & `Redstone`)

At **each** stage (`Mild`, `Medium`, `Strong`), you may apply **either** `Glowstone Dust` **or** `Redstone Dust` (mutually exclusive within the same stage, just like vanilla potions). When you advance to the next stage with another `Roasted Coffee Bean`, your previous bonuses **carry over** and the modifier slot unlocks again for the new stage!

| Reagent | Effect on Current Bottle | Rule |
| :--- | :--- | :--- |
| **Glowstone Dust** | **`+1` Speed level**, halves current duration (`÷ 2`) | Max 1 modifier per stage (locks Redstone for this stage) |
| **Redstone Dust** | Multiplies current duration by **`8/3`** (`× 2.667`) | Max 1 modifier per stage (locks Glowstone for this stage) |
| **Gunpowder** | Converts into **Splash Coffee** (`Mild` / `Medium` / `Strong`) | Preserves exact Speed, duration, and stage lock |

---

## Example Builds

### 1. All-Day Marathon Brew (Triple Redstone)
Perfect for keeping a trading hall running for more than a full Minecraft day (`20:00`):
1. `Water Bottle` + `Bean` → **Mild Coffee** (`Speed I`, `0:50`)
2. + `Redstone` → **Mild Coffee** (`Speed I`, `2:13`)
3. + `Bean` → **Medium Coffee** (`Speed II`, `3:03`)
4. + `Redstone` → **Medium Coffee** (`Speed II`, `8:08`)
5. + `Bean` → **Strong Coffee** (`Speed III`, `8:58`)
6. + `Redstone` → **Strong Coffee** (**`Speed III`, `23:55`**)

### 2. Hyper-Espresso (Triple Glowstone)
Maximum movement speed burst:
1. `Water Bottle` + `Bean` → **Mild** (`Speed I`, `0:50`) + `Glowstone` → (`Speed II`, `0:25`)
2. + `Bean` → **Medium** (`Speed III`, `1:15`) + `Glowstone` → (`Speed IV`, `0:37`)
3. + `Bean` → **Strong** (`Speed V`, `1:27`) + `Glowstone` → (**`Speed VI`, `0:43`**)

### 3. Hybrid Brews
Mix and match freely across stages — for example, **Redstone** on Mild (`2:13`), **Glowstone** on Medium (`Speed III`, `1:31`), and **Redstone** on Strong (**`Speed IV`, `6:18`**).
