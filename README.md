# ScreepsAI

![JavaScript](https://img.shields.io/badge/JavaScript-ES5-F7DF1E?logo=javascript&logoColor=black)
![Screeps](https://img.shields.io/badge/game-Screeps-3a8fb7)
![Status](https://img.shields.io/badge/status-archived-lightgrey)

My first AI for [Screeps](https://screeps.com), the MMO strategy game you play by writing JavaScript. It runs a small colony across one or more rooms: spawning workers by role, running towers, and claiming a second room.

> Archived (last updated 2020). Its successors are [Screep2](https://github.com/MCampos/Screep2) and [screeps-empire](https://github.com/MCampos/screeps-empire).

## What it does

Each tick, `main.js`:

1. **Cleans memory** for creeps that have died.
2. **Walks every owned room and its spawns**, grouping that room's creeps by role.
3. **Runs towers**: attack the closest hostile, otherwise repair the closest damaged structure (below 5,000 hits).
4. **Spawns to fixed quotas** per role, with larger bodies once the room's energy allows, and sends claimers to a target room.
5. **Runs every creep's role** and logs a per-room summary to the console.

## Roles

| Module | Role |
| --- | --- |
| `role.harvester.js` | Mines energy and fills spawns and extensions; upgrades the controller when everything is full |
| `role.upgrader.js` | Upgrades the room controller |
| `role.builder.js` | Builds construction sites, optionally in a target room (`memory.target`) |
| `role.repairman.js` | Repairs damaged structures |
| `role.drepair.js` | Repairs defensive structures (walls and ramparts) |
| `role.claimer.js` | Travels to `memory.target` and claims its controller |

## Running it

Copy the `.js` files into a Screeps code branch (in-game editor, or the Screeps desktop client's local folder) and set it as the active branch. `main.js` exports the `loop` the game calls every tick.

Spawn names and target room names (for example `MattHQ`, `W2N7`) are hard-coded in places and will need changing for another account.

## Tech

Plain JavaScript on the Screeps runtime API, with lodash (`_`), which the game provides as a global.
