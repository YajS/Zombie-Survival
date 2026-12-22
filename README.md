# Zombie Survival game — Stage 1: The Jungle

A single-file, side-scrolling 2D survival game built with HTML5 Canvas and JavaScript. Fight through a moonlit jungle, scavenge weapons and supplies, and reach the safe house before the horde overwhelms you.

## ▶️ How to Play

### Option 1: Play online (easiest)
**[Click here to play Zombie-Survival-game in your browser](https://htmlpreview.github.io/?https://github.com/YajS/Zombie-Survival/blob/main/zombie_survival_stage_1.html)**

Nothing to install. Use a PC with a keyboard; Chrome, Edge, or Firefox work best.

### Option 2: 
Play offline:
1. Click the green **Code** button on this page → **Download ZIP**.
2. Unzip the folder.
3. Double-click **`zombie_survival_stage_1.html`**. It opens in your browser and runs right away.

## Gameplay

- Survive a long jungle route through six named sections and reach the safe house.
- Fight three enemy types: shambling zombies, fast zombies, and explosive zombies.
- Start with fists; find a crowbar for melee combat and a pistol with limited ammunition.
- Collect mocktail supplies and ignite groups of zombies. Burning explosive zombies can detonate.
- Monitor health, weapon/ammo, kills, and mission progress in the HUD.
- Enjoy original canvas-drawn scenery, characters, particles, and sound effects generated with the Web Audio API; no external game assets or libraries are required.

## Screenshots

![Zombie-Survival screenshot 1](Assets/Screenshot%202026-12-20%20212342.png)

![Zombie-Survival screenshot 2](Assets/Screenshot%202026-12-20%20212410.png)

![Zombie-Survival screenshot 3](Assets/Screenshot%202026-12-20%20212534.png)

## Controls

| Action | Controls |
| --- | --- |
| Move | `A` / `D` or `←` / `→` |
| Run | `Shift` + move |
| Jump / flying kick | `W`, `↑`, or `Space` |
| Crouch | Hold `↓` while standing still |
| Punch / swing crowbar | `J` |
| Fire pistol | `K` |
| Throw a mocktail | `L` |
| Switch crowbar / pistol | `Q` or mouse wheel |
| Use selected weapon | Left mouse button |
| Enter the safe house | `E` near the door |
| Pause / resume | `Esc` |
| Mute / unmute | `M` |

## Weapons and supplies

- **Fists:** Basic melee attack available from the beginning.
- **Crowbar:** Find it early; a clean head hit kills a standard zombie instantly, while body hits stagger.
- **Pistol:** Found later in the mission. Starts with 10 bullets; a later ammo supply can add rounds. Ammunition is limited.
- **Mocktail:** A throwable incendiary supply. It ignites nearby zombies, and burning exploders detonate.

## Running the game

Once `zombie_survival_stage_1.html` is added to the repository, open it in a modern desktop browser. The game is designed for a landscape display and runs without a build step, server, or external dependencies. Audio starts after the first user interaction and can be toggled with `M` or the sound button.

## Mission outcome

Reach the safe-house door and press `E` to complete Stage 1. If your health reaches zero, the run ends; you can retry the stage from the game-over screen. Stage 2 is not included in this build.
