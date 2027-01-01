# Snake Game v2

A dependency-free Snake game in plain HTML, CSS and JavaScript. Open `index.html` and play, English and French.

Three modes, special foods, skins, trophies, two themes, full screen and a settings menu. The first version of the game lives in the [snake-game](https://github.com/Ueudje/snake-game) repository.

## Project structure

```text
.
├── index.html        # Page structure and accessibility labels
├── css/
│   └── style.css     # Look and layout, themes (Neon, Retro LCD), phone and landscape layouts
├── js/
│   └── script.js     # Numbered sections: settings, content, text (EN/FR), saved data, sound, rules, drawing, menu, input
├── LICENSE           # MIT
└── README.md
```

If `index.html` is missing a control that `js/script.js` looks up, a red message sits at the bottom instead of failing silently. `css/style.css` is not compared.

## Modes

| Mode | Rules |
|---|---|
| **Classic** | Walls are deadly. The snake speeds up every 5 points, 9 ms per level, from 130 ms down to 70 ms. |
| **Time Attack** | 60 seconds, starting at level 2. Walls wrap around. Clock foods add 5 seconds. |
| **Daily Challenge** | Same rocks and apple order for everyone on a given (UTC) day. Reach 12 points. One best score per day. Always plays at Normal speed. |

Pick a mode on the start screen (or press **1 / 2 / 3**).

## Special foods

Once the score reaches 2, each apple has a 30% chance to leave one. It vanishes after 9 seconds and blinks for the last 3. Each one has its own colour and shape.

| Food | Effect |
|---|---|
| Golden apple | A gold star. +3 points and +3 length |
| Blue diamond | **Slow-mo** for 6 s. Each step takes 1.6 times as long |
| Orange hexagon | **Double points** for 9 s |
| Violet ring | **Ghost**: pass through your own body for 5 s |
| White clock | +5 s (Time Attack only) |

## Themes, skins and trophies

- **Themes** (Menu > Style): **Neon** (the glowing default) and **Retro LCD** (square pixels on a green handheld screen, with quiet square-wave beeps). Skins only recolour the snake in Neon; Retro LCD is one colour.
- **Skins and trophies:** 11 trophies and 8 snake skins. Earning a trophy can unlock a skin.
- Everything is saved in your browser.

## Controls

| Action | Keyboard | Touch |
|---|---|---|
| Steer | Arrow keys or W A S D (physical keys, so AZERTY, Arabic and other layouts work; the on-screen labels switch to Z Q S D on AZERTY) | Swipe, or the on-screen D-pad |
| Start / play again | Enter, Space, or a direction key | Tap the message |
| Pause / resume | Space, P or Esc | Pause button |
| Sound | M | Menu or start screen |
| Full screen | F | Full screen button (start screen, controls row on wide screens, Menu > Settings) |

Quick presses are kept, up to 2 turns, and used one per step. A swipe counts after the finger moves 18 pixels. The D-pad turns on automatically on touch screens. A round starts with a 3-2-1 countdown, and resuming gives a 2-1. Each number stays for 350 ms, then GO stays for 450 ms. The game also pauses when you leave the tab. After a crash the result waits 450 ms, and keys do nothing for 700 ms.

## Settings (Menu > Settings)

- **Game:** starting speed (Relaxed adds 30 ms, Normal leaves the step alone, Fast subtracts 25 ms), pause when the window loses focus.
- **Sound and feel:** sound on/off, volume (it starts at 80), screen shake, vibration (phones).
- **Display:** language (English / Français), full screen, on-screen D-pad, grid lines, high contrast.

Resetting progress keeps these settings.

Full screen is not available on iPhone Safari (Apple does not allow it for web pages). On iPhone, use Share > Add to Home Screen.

## Run it

Open `index.html` in Chrome, Edge, Firefox or Safari. No build step and no install.

For a local server instead (optional):

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Publish on GitHub Pages

1. Push this repository to GitHub.
2. Open **Settings > Pages**, choose **Deploy from a branch**, then the `main` branch and the `/ (root)` folder, and save.
3. After a minute or two the game is live at `https://<your-name>.github.io/snake-game-v2/`.

All paths are relative so it also works from a sub-folder. After updating, refresh with Ctrl+F5 (Cmd+Shift+R on Mac) to skip the browser cache.

## Tweaking

- The top of `js/script.js` holds every number you are likely to change: speeds, levels, special-food chances and timings, the Daily goal, board size.
- Every word on screen is in the **Text** section of `js/script.js`, in English and French. Adding a language means copying the `fr` block, translating it, and adding it to `LANGUAGES`.
- Modes, special foods, skins and trophies are plain lists in the **Content** section.
- Colours live as variables at the top of `css/style.css`. A theme is one block that replaces those variables (see "Themes" at the end of the file). New skin colours go in as one `[data-skin="name"]` line.

## Ideas for later

Leaderboards need a server to check scores, because anything stored in the browser can be edited. The game is ready for that: rounds already run from a seed, so a server could replay a recorded run and verify it.
