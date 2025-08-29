# Custom Trial Spawner Activation

In this modpack, you can use a **special ritual** involving a **Copper Grate** block to activate a **Trial Spawner**. This mechanic allows players to summon specific mob trials based on the structure they build.

---

## 🔑 Requirements
1. **Time of Day**  
   - The ritual **only works at night**.  
   - If you try during the day, you’ll get a message:  
     *"This can only be activated at night."*

2. **Item Requirement**  
   - You must be holding a **Trial Key** (`minecraft:trial_key`).  
   - Without it, you’ll get:  
     *"You need to hold a Trial Key."*

3. **Structure Setup**  
   - Place a **Copper Grate** (`minecraft:copper_grate`) as the activation block.  
   - **Directly underneath** the Copper Grate:  
     - Center block must be a **Copper Block**.  
     - Four side blocks (N, S, E, W) must be **Chiseled Copper**.  
     - Four corner blocks (diagonals) must all be the **same type**.  

---

## 🧱 Valid Corner Blocks & Their Trials
The corner blocks determine **which mob trial** the spawner will summon.

| Corner Block                      | Trial Spawned   |
|-----------------------------------|-----------------|
| Chiseled Tuff                     | Breeze          |
| Nether Bricks                     | Blaze           |
| Moss Block                        | Slime           |
| Chiseled Sandstone                | Husk            |
| Stone Bricks                      | Silverfish      |
| Packed Ice                        | Stray           |
| Chiseled Polished Blackstone      | Piglin          |
| Soul Soil                         | Ghast           |
| Dark Oak Log                      | Pillager        |
| Emerald Block                     | Vindicator → Evoker (special case) |

> ⚠️ **Note:** All four corner blocks must match. If they don’t, you’ll see:  
> *"All corner blocks must match."*

---

## ⚔️ Special Case – Vindicator → Evoker
If you use **Emerald Blocks** as the corner blocks:
- The **normal trial spawner** will summon **Vindicators**.  
- The **ominous trial spawner** (harder variant) will summon **Evokers**.  

---

## ▶️ How to Activate
1. Build the structure under the **Copper Grate**.  
2. Hold a **Trial Key** in your main hand.  
3. Right-click the **Copper Grate at night**.  
4. If the structure is valid:  
   - The Copper Grate will transform into a **Trial Spawner**.  
   - The Trial Key will be consumed.  
   - You’ll see:  
     *"Trial spawner set for [mob]!"*  

If anything is wrong, the game will tell you what’s missing or incorrect.

---

## ✅ Summary
- Must be **nighttime**.  
- Must use a **Trial Key**.  
- Correct **Copper-based structure** with **matching corners**.  
- Each valid corner block corresponds to a specific **trial mob**.  
- **Special Case:** Emerald Block trials lead to Evokers.  

This system allows players to **choose their challenge** by constructing the correct ritual structure!

