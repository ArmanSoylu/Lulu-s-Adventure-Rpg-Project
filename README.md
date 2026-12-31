# Lulu's Adventure

![GameMaker](https://img.shields.io/badge/GameMaker-000000?logo=gamemaker&logoColor=white)

A top-down action RPG made with GameMaker: explore a village, a river and a cave, fight slimes and bats, buy items and help an NPC find a lost hat.

## Features

- **Combat:** sword attack, dodge roll, knockback and enemies that wander, chase and attack
- **Items:** bombs, a bow and a grappling hook, bought in the shop or found on the way
- **Things to lift and throw,** such as pots and bombs
- **Dialogue with choices** and a small quest ("The Hat Quest")
- **Three save slots** that store the room, health, money, items and quest progress
- **Four areas:** village, river, cave and shop

## Controls

| Action | Key |
|---|---|
| Move | Arrow keys or `W` `A` `S` `D` |
| Interact, or roll if nothing is in reach | `Space` |
| Attack | `Shift` |
| Use the selected item | `Ctrl` |
| Change item | `Q` / `E` |
| Pause | `Esc` |

## How it is built

- **The player is a state machine.** Walking, attacking, rolling, bumping into a wall, using the hook and dying are separate scripts (`scripts/PlayerState*`), and the player object runs whichever one is active.
- **Shared behavior is inherited.** Enemies, items, NPCs and pots build on the parent objects `pEntity`, `pEnemy` and `pCollectible`.
- **The game saves as JSON.** `SaveGame` writes the global state to a map, encodes it and stores it per slot.
- The game runs at a resolution of 320×180 with 16-pixel tiles, scaled up to the window.

## Evaluation

- **Works well:** new enemies and items need little code, because states and parent objects are cleanly separated.
- **Could be better:** the game is short, there is no controller support, and two debug keys are still active (`R` restarts the game, `T` shows a test message).

## Run it

Open `Lulu's Adventure.yyp` in GameMaker (saved with version 2023.6) and press `F5`.

## Credits

Assets by Shaun Spalding, whose tutorials this project is based on.
