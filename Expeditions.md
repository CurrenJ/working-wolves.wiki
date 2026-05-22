# Expeditions

## How It Works

When you dispatch a wolf, the server runs a tick-based simulation for the duration of the expedition. Every 8–30 seconds (randomized), an **event** fires. Events are one of three types:

- **Travel** — the wolf moves through the environment, no loot, minor tool wear
- **Discovery** — the wolf finds something (ore vein, mob encounter, tree stand)
- **Hazard** — the wolf faces danger; injures it if it has no food

The mix of event types shifts as the expedition progresses through zones (see below). When the expedition ends, the wolf returns and deposits everything into the Dog Bed.

## Zones

Each expedition passes through three zones based on elapsed time:

| Zone | Elapsed Time | Travel | Discovery | Hazard | Notes |
|---|---|---|---|---|---|
| 0 | 0–24% | 50% | 40% | 10% | Surface/entry level |
| 1 | 25–74% | 30% | 45% | 25% | Mid-depth |
| 2 | 75–100% | 25% | 45% | 30% | Deepest, rarest loot |

Zone 2 is where diamonds appear (mining) and the rarest mob drops occur (hunting). Only **Tier 2+ collars** access zone 2 fully; **Tier 3** is required for diamonds specifically.

The floor of the Dog Bed preview window gradually transitions between zone palettes as the expedition progresses — watch it shift from stone to deepslate.

## Hazards and Food

Each hazard event drains the wolf's satiation. When satiation hits zero, it eats one food item from its bag. Without food, the wolf accumulates injuries. At **3 injuries**, the expedition fails and the wolf returns empty.

Food values are based on nutrition — steak and cooked chicken go a long way; rotten flesh is a last resort. Keep a few food items in the bag for longer expeditions.

## Death

Death is rare but possible. The probability scales with: missing food, no armor, high-danger biome, and long expedition duration. A well-stocked Tier 3 wolf with armor and food has well under a 1% death chance per expedition.

If a wolf dies: it's removed from the world, the collar is lost, and all bag contents drop at the bed location.

## Tool Durability

Tools take damage during expeditions:

| Event Type | Durability Cost |
|---|---|
| Travel | 1 |
| Discovery | 3 |
| Light hazard | 1 |
| Moderate hazard | 2 |
| Severe hazard | 3 |

**Enchanted tools never break** — they cap at 1 durability remaining. Unenchanted tools that reach 0 durability break and the wolf switches to a spare if one is in the bag.

**Unbreaking** reduces damage per event: at Unbreaking III, each durability hit has a 1-in-4 chance of being skipped.

## Rare Events

Every event roll has a small chance of triggering a rare discovery:

- **2.5%** chance for a single-role rare event (e.g., an unusual ore pocket, a rare mob)
- **12%** chance for a cross-role rare event when the wolf has two or more roles active simultaneously (e.g., an abandoned mineshaft yields both ores and artifacts)

Rare events are also biome- and zone-gated — some only fire in specific biomes or in zone 2.

## Mixed Roles

A wolf with multiple tool types (e.g., pickaxe + sword) handles multiple roles on the same expedition. Discovery events are split proportionally among active roles, so you get variety rather than focus. Total yield is similar to a specialist — just spread across categories.

## The Journal

The Dog Bed GUI shows a live text journal of the expedition as it unfolds. Each event produces a line describing what happened. The full log persists in the bed after the expedition ends, until the next one begins.

## Expedition Durations

| Collar Tier | Duration | Approx. Events |
|---|---|---|
| 1 (Leather) | 10 minutes | 24–75 |
| 2 (Iron-Studded) | 18 minutes | 36–135 |
| 3 (Gold-Trimmed) | 25 minutes | 50–188 |

Event count varies because the interval between events is randomized (8–30 seconds each).
