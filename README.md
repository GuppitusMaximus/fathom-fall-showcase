# Fathom Fall

**Build a tidekin party, turn your equipment into lasting power, and descend toward the Dungeon Heart.**

Fathom Fall is a portrait-first browser roguelike built with Phaser. Battles unfold automatically; your decisions happen in the party you assemble, the equipment you arrange, the provisions you prepare and the paths you take.

### ▶️ [Play the browser demo at fathomfall.com](https://fathomfall.com)

Play in your browser without an install. The demo includes the full descent and the Dungeon Heart—it no longer ends after the first 20 floors. This page describes **v0.144.7 (November 2026)**.

> The game source is private. This public repository showcases the game and its development. Fathom Fall is built through the [FishTank](https://github.com/GuppitusMaximus/fish-tank) agent workflow: human direction and approval, with coding agents supporting implementation, QA and releases.

## Gameplay in motion

Fresh captures from **v0.144.7**, recorded **November 11, 2026**. These six-second loops show automatic combat, Sunken Reef exploration and a Sewer camp.

<table align="center">
  <tr>
    <td align="center"><img src="docs/media/battle-0.144.7.gif" width="260" alt="Animated v0.144.7 Sewer battle showing tidekin attacks, special moves and changing health bars"></td>
    <td align="center"><img src="docs/media/exploration-0.144.7.gif" width="260" alt="Animated v0.144.7 Sunken Reef exploration scene with moving water and encounter destinations"></td>
    <td align="center"><img src="docs/media/camp-0.144.7.gif" width="260" alt="Animated v0.144.7 Sewer camp with resting tidekin, a flickering fire and Delver's Catch"></td>
  </tr>
  <tr>
    <td align="center"><sub>Automatic battles</sub></td>
    <td align="center"><sub>Explore the Sunken Reef</sub></td>
    <td align="center"><sub>Rest and prepare at camp</sub></td>
  </tr>
</table>

## What a run looks like

Begin in the **Delver’s Ledger**. In the browser demo, **Fortune’s Catch** draws your delver and offers starter tidekin to build around. Then choose your route through four ten-floor zones before reaching the Dungeon Heart.

```mermaid
flowchart TD
    L["Delver's Ledger<br/>Fortune's Catch + starter tidekin"] --> Z["Choose a zone route"]
    Z --> F["Delve through a ten-floor zone"]
    F --> E["Encounters, battles and spoils"]
    E --> C["Camp<br/>prepare · equip · fish · formation"]
    C --> F
    F --> P["Zone-ending rival battle"]
    P --> M["Medallion<br/>bank a Soul or open the Eye"]
    M --> N{"Four zones completed?"}
    N -->|No| Z
    N -->|Yes| H["Dungeon Heart<br/>camp, encounters and rival battles"]
    H --> O{"Escape or be devoured?"}
    O -->|Not yet| H
    O -->|Outcome reached| R["Run ends"]
```

The route draws from **The Sewers, The Fry Pits, Sunken Reef, Bone Crypts, The Pale Delta, The Underdeep, The Gilded Vaults, Molten Forge, Frozen Abyss** and **The Hive**. The final **Dungeon Heart** brings the total to eleven zone themes; you do not visit them all in one run.

The Heart is a repeating final challenge, rather than a fixed finish at floor 50. Your accumulated rival victories and defeats determine whether you escape or are devoured.

## Three delvers, three ways to build

| Delver | Party and equipment style |
|---|---|
| **The Abyssal Angler** | Two tidekin fight beside Bernie, with Harmony accompanying the Angler’s equipment puzzle. Arrange gear in the tacklebox and tie pieces into permanent knots. |
| **Saba the Divine** | Three tidekin, guided by Winnie’s light. Fill Reliquary chambers with equipment, then offer it to grow Regalia that empower the party. |
| **Fabricio the Flamekeeper** | Three tidekin and the Bacana Grill. Arrange gear on two racks, then cook a batch for a party meal and lasting Well Fed bonuses. |

“Permanent” build bonuses last for that run. Each delver asks the same tempting question: keep equipment working now, or consume it to make room and grow stronger?

For the Angler, equipment position determines which formation line receives its effects. Tying off eligible connected pieces frees board space and preserves part of their power as knots. Saba’s full-chamber offerings and Fabricio’s cooking racks give the other delvers their own approach to that tradeoff.

Combat combines party formation, attacks, special moves and six elements: **Pyre, Frost, Blight, Tide, Hex** and **Shell**. Fathom Pressure escalates long fights, so preparation matters even when neither side falls quickly.

## Recover and prepare at camp

- **Manage Food Stores.** Portions support cooking and barter, while flavour ingredients shape what you can prepare.
- **Prepare provisions.** Meals such as Quickfire supper, Shellpot and Rescue stew support the fights ahead; packed rations help wounded survivors between Monster Den waves.
- **Adjust your formation.** Visit the Tide Pool to inspect recruits and change your active party.
- **Fish in Delver’s Catch.** Cast and reel for equipment, ingredients, portions or recruits. A Countercurrent Offering consumes an unequipped trophy to steer the catch toward a complementary trait.
- **Rework your equipment.** Return to your delver’s tacklebox, Reliquary or grill before the next encounter.

## Face recorded rivals

Rival battles are asynchronous: you can face a recorded build without its player being online. Ghost records preserve the opponent’s party and combat specifications, with compatibility checks controlling which records a release can use.

A victory banks a **Delver’s Soul** for the run. A defeat opens the **Dungeon Heart’s eye** further and costs portions. The medallion tracks both sides of your descent, and those accumulated results matter in the Heart.

When matchmaking cannot provide an opponent, the game can offer a **Generated Rival** so the run can continue. Choosing that fallback gives up the run’s account rewards; a generated rival is not another player’s recorded run.

## Screenshots

Click a screenshot to open the full-size image.

<table align="center">
  <tr>
    <td align="center"><a href="docs/media/exploration-0.144.7.png"><img src="docs/media/exploration-0.144.7.png" width="260" alt="Sunken Reef route choices in Fathom Fall v0.144.7"></a></td>
    <td align="center"><a href="docs/media/battle-0.144.7.png"><img src="docs/media/battle-0.144.7.png" width="260" alt="Pincerguard, Mudwhisker and Bernie fighting Sewer Rats and a Gelatinous Cube in v0.144.7"></a></td>
    <td align="center"><a href="docs/media/camp-0.144.7.png"><img src="docs/media/camp-0.144.7.png" width="260" alt="Sewer camp with the Tide Pool, Delver's Catch and provisions in v0.144.7"></a></td>
  </tr>
  <tr>
    <td align="center"><sub>Choose your next encounter</sub></td>
    <td align="center"><sub>Tidekin attacks and special moves</sub></td>
    <td align="center"><sub>The party at camp</sub></td>
  </tr>
</table>

<table align="center">
  <tr>
    <td align="center"><a href="docs/media/tacklebox-0.144.7.png"><img src="docs/media/tacklebox-0.144.7.png" width="320" alt="The Angler's tacklebox in v0.144.7, with equipment arranged across the party's formation lanes"></a></td>
    <td align="center"><a href="docs/media/fishing-0.144.7.png"><img src="docs/media/fishing-0.144.7.png" width="320" alt="Delver's Catch in v0.144.7, with a fishing rod and targets in shallow, channel and deep water"></a></td>
  </tr>
  <tr>
    <td align="center"><sub>Arrange gear in the tacklebox</sub></td>
    <td align="center"><sub>Aim a cast in Delver's Catch</sub></td>
  </tr>
</table>

Captured from the released game with disposable local run setups. [Capture details](docs/media/README.md).

## How it is built

Fathom Fall uses **Phaser 3.90, Vite 6 and JavaScript modules**, with Capacitor-based iOS and Android shells. The game includes local run saves with format migrations, versioned rival records and compatibility checks for native game updates.

## Availability and project status

| Capability | Status |
|---|---|
| Browser demo | Play at [fathomfall.com](https://fathomfall.com), including the descent into the Dungeon Heart. |
| Accounts | Guest and signed-in account support is implemented. Available sign-in options depend on the platform. |
| Saved runs | Stored locally in the browser or app. Account sign-in is not a promise of cross-device run transfer. |
| Native iOS and Android | Native shells and in-app game update support exist. Public App Store and Google Play availability is not confirmed here. |

Fathom Fall remains under active development.
