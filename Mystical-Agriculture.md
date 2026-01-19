# Absolute Guide to Mystical Agriculture Mob Loot

This system modifies how mobs drop essence based on the tier of the sword used. When a higher-tier essence drops, it **replaces** the standard `mysticalagriculture:inferium_essence` drop.

---

## Essence & Mob Requirements
Each essence tier is locked behind a specific group of mobs and a minimum sword tier.

| Essence Item ID | Target Mobs | Min. Sword Required | Base Drop Chance |
| :--- | :--- | :--- | :--- |
| `prudentium_essence` | Pig, Chicken, Cow, Sheep, Squid, Fish, Slime, Turtle, Armadillo | **Prudentium** | 50% |
| `tertium_essence` | Zombie, Skeleton, Creeper, Spider, Phantom, Rabbit | **Tertium** | 50% |
| `imperium_essence` | Breeze, Blaze, Ghast, Enderman | **Imperium** | 50% |
| `supremium_essence` | Wither Skeleton | **Supremium** | 50% |
| `insanium_essence` | Wither, Ender Dragon | **Awakened Supremium** | 50% |

---

## Sword Tier Scaling
Higher tier swords increase the drop rate of lower-tier essences. Using a better sword makes your farming more efficient.

### 1. Passive Mob Farming (Prudentium Drops)
*Targets: Pig, Chicken, Cow, Sheep, Squid, Fish, Slime, Turtle, Armadillo*
* **Prudentium Sword:** 50% chance
* **Tertium Sword:** 62.5% chance
* **Imperium Sword:** 75% chance
* **Supremium Sword:** 87.5% chance
* **Awakened Supremium Sword:** **100% chance** (Guaranteed)

### 2. Common Hostile Farming (Tertium Drops)
*Targets: Zombie, Skeleton, Creeper, Spider, Phantom, Rabbit*
* **Tertium Sword:** 50% chance
* **Imperium Sword:** 62.5% chance
* **Supremium Sword:** 75% chance
* **Awakened Supremium Sword:** 87.5% chance

### 3. Elite/Nether Farming (Imperium Drops)
*Targets: Breeze, Blaze, Ghast, Enderman*
* **Imperium Sword:** 50% chance
* **Supremium Sword:** 62.5% chance
* **Awakened Supremium Sword:** 75% chance

### 4. Wither Skeleton Farming (Supremium Drops)
* **Supremium Sword:** 50% chance
* **Awakened Supremium Sword:** 62.5% chance

### 5. Boss Farming (Insanium Drops)
*Targets: Wither, Ender Dragon*
* **Awakened Supremium Sword:** 50% chance

---

## Technical Implementation Notes
* **Hand Check:** You must be holding the sword in your **Main Hand** (`mainhand`) at the moment the entity dies.
* **Loot Overwrite:** If the sword check passes and the random chance roll is successful, the script executes `.removeLoot('mysticalagriculture:inferium_essence')`. This prevents "double-dipping" with lower-tier essences.
* **Compatibility:** This logic is applied via `LootJS` and affects all entities defined in the `tiers` array within the script.