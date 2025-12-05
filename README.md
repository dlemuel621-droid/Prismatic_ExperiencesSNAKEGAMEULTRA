# Snake Eater: Premium Edition (No-Emoji)

Snake Eater: Premium Edition is a modern, expanded version of the classic Snake game, built with **Python** and **Pygame**.

This version keeps the classic "eat to grow" idea, but adds:

- Multiple **game modes** (Classic, Wrap, Chaos, Hardcore, Squad)
- Different **biomes** with custom colors and weather
- **Weather effects**: snow, rain, and sand particles
- **Hunters**: enemy snakes that chase you
- A moving **boss bar** hazard at higher levels
- An **ally snake** in Squad mode that helps collect food
- **Powerups**: ghost, slow, bonus, shield, freeze
- **Moving walls** in Chaos/Hardcore modes
- **Snakebucks** currency earned from playing
- **Unlockable skins** purchased with Snakebucks in a shop
- **Titles and achievements** that track your progress

This is a **no-emoji** version of the game, so it runs correctly on environments where some Unicode emoji characters are not supported.

---

## Requirements

- Python 3.8+ (tested on 3.9)
- Pygame

Install Pygame with:

```bash
pip install pygame
How to Run

Clone or download this repository.

Open a terminal/command prompt inside the project folder.

Run:

python snake_premium_no_emoji.py


The game window should open.

Controls

W / A / S / D – Move the snake

E – Shockwave ability (pushes hunters away, cooldown)

ESC – Quit the game

On Game Over:

R – Restart with the same settings

M – Back to main menu

Game Modes

Classic – Borders are deadly, no hunters or moving walls.

Wrap – Leaving one edge makes you appear on the opposite side.

Chaos – Moving walls, hunters, powerups, boss bar.

Hardcore – Faster game, more danger, fewer powerups.

Squad – You + ally snake vs hunters.

Biomes & Weather

Each biome has its own look and weather:

Forest Grove – Green, calm, clear weather.

Desert Dunes – Sandy colors, sand particle effect.

Frozen Lake – Icy theme with falling snow.

Neon City – Dark neon grid with rain.

Christmas Plaza – Festive red/green style with snow (special event biome).

Progression & Economy

Snakebucks are earned from score milestones.

Snakebucks can be used to unlock skins in the in-game shop.

The game saves:

Best score

Unlocked skins

Earned badges/achievements
to a file named snake_profile.json.

Skins

Starting skins:

Classic

Neon

Unlockable skins (cost Snakebucks):

Fire

Ocean

Galaxy

Shadow

The Christmas skin is automatically unlocked during December.

Achievements & Titles

The game tracks achievements like:

First food eaten

Reaching certain score thresholds

Surviving hunters for a long time

Playing in the Christmas biome during December

Titles above your HUD change with your score, for example:

[Tiny Worm]

[Snake Rookie]

[Snake Eater]

[Serpent Master]

[Legend of the Grid]
