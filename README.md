# Vale Wars

A storybook strategy game that runs in the browser. Raise an army, hold the line and lead the Vale's banners across eleven kingdoms, on land and at sea.

**[Play Vale Wars in your browser](https://valewars.netlify.app/)**

Best played on a desktop or laptop.

[![Vale Wars title screen](screenshots/title.jpg)](https://valewars.netlify.app/)

## The game

- **Land battles:** mine gold, train troops, capture strongholds and bring down the enemy keep.
- **Sea battles:** command a fleet of longboats, frigates, fireships and ships of the line, and fight over sea forts.
- **A campaign map:** 28 places to take, each kingdom with its own champions and traits, plus upgrades and relics to earn.
- **Commanders who adapt:** late in the campaign, enemy commanders watch how you fight and change what they train. They only count troops they can see, and they get no free units.
- **A guided tour:** a sample land battle and a sample sea battle teach the basics.

| Land | Sea |
| --- | --- |
| ![A land battle](screenshots/land-battle.jpg) | ![A sea battle](screenshots/sea-battle.jpg) |

![The campaign map](screenshots/world-map.jpg)

## Controls

| Key | Action |
| --- | --- |
| `1` to `5` | Train troops or ships |
| `Q` `W` `E` | Defend, hold, attack |
| Click or `Space` | Fire a volley or broadside |
| Right-click | Plant the banner and hold there |
| `X` `C` `V` | Special orders |
| `A` `D` or arrow keys | Move the camera |
| `H` | Open the manual |

## How it's built

Plain HTML, CSS and JavaScript on a 2D canvas, with no game engine or framework.

- **Art and sound are code.** The game loads no image or audio files. Troops, ships, castles and scenery are drawn on the canvas, and the sounds and music are generated with Web Audio.
- **Fixed-step simulation.** Battles run at 60 steps a second, separate from drawing.
- **Replayed tour.** The sample battles run scripted orders through the real game with a fixed random seed, so they play out the same way each time.
- **Safe saves.** Progress is kept in the browser with a backup, and damaged saves are repaired on loading.
- **Headless battle tests.** A test player can fight chosen battles from the command line, which helped balance the campaign.

## Source code

The code is in a private repository. If you're a recruiter or reviewer and would like to see it, get in touch and I'll share access.

## Credits

Designed and directed by Mehar Mayank, and built with AI coding tools.

Copyright 2026 Mehar Mayank. All rights reserved. Please don't copy, rehost or resell the game or its art.
