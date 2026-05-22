# Roles

A wolf's role is determined by what tools are in its bag at dispatch. No manual assignment needed — just pack the right tools.

---

## Mining

**Requires:** Pickaxe in bag

The wolf descends through cave systems, discovering ore veins. Deeper zones yield rarer ores, and your pickaxe's enchantments directly affect the results.

### Ore Availability by Zone

| Ore | Zones | Notes |
|---|---|---|
| Coal | 0–2 | Common in all zones |
| Copper | 0–2 | Common |
| Iron | 0–2 | Common |
| Flint | 0–2 | From gravel pockets |
| Lapis | 0–2 | Mid-weight |
| Gold | 1–2 | Zone 1+ only |
| Redstone | 1–2 | Zone 1+ only |
| Amethyst | 2 | Deep only; Tier 2+ collar |
| Diamond | 2 | Deep only; **Tier 3 collar required** |

Biome bonuses also apply — mountain and cave biomes increase ore yields by 25% for most ore types. See [Biomes](Biomes).

### Enchantments

| Enchantment | Effect |
|---|---|
| **Fortune** | Increases drop count per discovery |
| **Silk Touch** | Returns ore blocks instead of refined drops (e.g., coal ore instead of coal); disables Fortune |
| **Unbreaking** | Reduces durability loss per event; enchanted pickaxes never fully break |

---

## Hunting

**Requires:** Sword, bow, crossbow, or mace in bag

The wolf tracks and engages hostile mobs. Deeper zones introduce rarer mob types with better drops.

### Mob Availability by Zone

| Mob | Zones | Notes |
|---|---|---|
| Skeleton | 0–2 | Always available |
| Zombie | 0–2 | Always available |
| Spider | 0–2 | Always available |
| Creeper | 0–2 | Safe to hunt — won't prime or explode |
| Wither Skeleton | 1–2 | Zone 1+ only |
| Enderman | 1–2 | Zone 1+ only |
| Slime | 1–2 | Zone 1+ only |
| Witch | 1–2 | Forest biomes |
| Drowned | 2 | Ocean biomes |
| Phantom | 2 | Ocean biomes |
| Blaze | 2 | Rare; special biomes |
| Pillager | 2 | Rare |

### Notable Drops

| Mob | Common Drops |
|---|---|
| Skeleton | 1–4 bones, 0–3 arrows |
| Zombie | Rotten flesh, carrots, potatoes |
| Spider | Spider eyes, string |
| Wither Skeleton | Bones, coal, rare wither skull |
| Witch | Redstone, glowstone, sugar, spider eyes |
| Enderman | Ender pearls |
| Drowned | Rotten flesh, copper, nautilus shells |

### Enchantments

**Looting** increases drop counts per mob (each level adds 0 to level additional drops per item type).

---

## Woodcutting

**Requires:** Axe in bag

The wolf fells trees and gathers wood. Unlike mining and hunting, woodcutting isn't zone-gated — all zones yield wood. What changes is the **biome** of the Dog Bed, which determines which tree types are available.

### Wood by Biome

| Biome | Primary Wood | Extras |
|---|---|---|
| Forest / Plains | Oak, Birch | Apples, saplings |
| Taiga / Mountain | Spruce | Sweet berries |
| Jungle | Jungle wood, bamboo | Cocoa beans |
| Dark Forest | Dark oak | Mushrooms |
| Savanna | Acacia | — |
| Cherry Grove | Cherry | Pink petals |
| Mangrove Swamp | Mangrove | Propagule |

Typical yield per discovery event is 2–5 logs, scaling with axe speed (iron axe = baseline).

---

## Companion Mode

When a wolf is idle near its owner (not on expedition), it acts as a physical companion using the same role logic:

- **Miner:** Scans a 64-block range for exposed ores and mines them autonomously.
- **Hunter:** Scans a 32-block range for hostile mobs and engages them. Retreats at 50% health, re-engages at 75%.
- **Woodcutter:** Scans nearby for logs and chops them.

Self-preservation applies in companion mode: wolves eat food to heal, avoid lava and large falls, and disengage from overwhelming fights.
