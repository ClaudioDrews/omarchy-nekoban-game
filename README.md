# Nekoban for Omarchy

A Sokoban puzzle game for [Omarchy](https://omarchy.org)'s **Game Vibes**, starring **Neko**, the classic desktop cat. It has over 44,000 levels and follows your desktop theme.

*Sokoban com o gato Neko para o Game Vibes do Omarchy, em português e inglês.*

<p align="center">
  <img src="screenshots/gamevibes-list.png" alt="Nekoban in the Game Vibes list, with its icon of Neko peeking over a crate" width="720">
</p>

## Install

Open the Omarchy menu and go to **Install › Gaming › Game Vibes**, then paste this address:

```
https://github.com/ClaudioDrews/omarchy-nekoban-game
```

Or, in a terminal:

```bash
omarchy games vibes install https://github.com/ClaudioDrews/omarchy-nekoban-game
```

Nekoban opens right away. Afterwards it is in Game Vibes, in the app launcher (`Super` + `Space`). You need an Omarchy release that includes Game Vibes.

To update it with your other games installed from git, run `omarchy games vibes update`. To remove it, run `omarchy games vibes remove nekoban`.

## What it looks like

Nekoban takes its colours from your Omarchy theme, dark or light, including its own board theme.

<p align="center">
  <img src="screenshots/title-dark.png" alt="Nekoban title screen in Tokyo Night: Neko sits on a pile of crates under the logo" width="400">
  &nbsp;
  <img src="screenshots/title-light.png" alt="The same title screen in Catppuccin Latte" width="400">
</p>
<p align="center">
  <img src="screenshots/level-dark.png" alt="A level in Tokyo Night, with the move counter and the actions with their keys on the right" width="400">
  &nbsp;
  <img src="screenshots/level-light.png" alt="The same level in Catppuccin Latte" width="400">
</p>

## How to play

Push every box onto a target. You can push boxes, but never pull them.

- **Over 44,000 levels** from three collections (borgar.net, sourcecode.se and Felix Schindler). **Journey** takes you from the easiest to the hardest, one after another.
- **Hints and solutions** come from a built-in solver. It runs on your computer, with no account and no internet.
- **Your place is kept.** Close Game Vibes in the middle of a level and Nekoban reopens it exactly where you left it. Records and finished levels are saved as well.
- **Also included:** a duel against the computer, a level editor, your play history and best times, and themes for the board.
- **Two languages:** English and Brazilian Portuguese, chosen from your system's language.

### Keys

| Key | What it does |
| --- | --- |
| Arrows / WASD | Move Neko (a click on the board walks there) |
| Z / U / Backspace | Undo |
| Y | Redo |
| R | Restart the level |
| H | Hint |
| + / − and 0 | Zoom in / out, reset the zoom |
| Esc / P | Pause |
| Q (on the pause screen) | Back to Game Vibes |
| Esc (title screen or home menu) | Back to Game Vibes |
| M | Sound on or off |
| ? | All the shortcuts of the current screen |

### Optional AI features

Nekoban plays completely offline. If you add your own [OpenRouter](https://openrouter.ai) key in Settings, it can also use a language model as the duel opponent and generate themes from a description. Those calls are paid to OpenRouter by your key.

## About this repository

This repository holds only what Game Vibes installs: the game as a single `index.html` that works offline with every level inside, and its `icon.svg`. The source code, the web version and the offline version live in [ClaudioDrews/nekoban](https://github.com/ClaudioDrews/nekoban). There you can also [play it in a browser](https://claudiodrews.github.io/nekoban/). This build is made there with `npm run release:vibes`.

Found a bug or have an idea? Open an issue in [ClaudioDrews/nekoban](https://github.com/ClaudioDrews/nekoban/issues).

## Credits

- **Levels:** [borgar.net](https://borgar.net), [sourcecode.se](https://www.sourcecode.se) and [Felix Schindler](https://felix-schindler.github.io). Each level still belongs to its author.
- **Neko:** sprites from xneko by Masayuki Koba, the X11 version of the classic desktop cat.
- **Solver:** a JavaScript reimplementation of the approach of Festival, Yaron Shoham's solver, using the port [dangarfield/sokoban-solver](https://github.com/dangarfield/sokoban-solver) as a reference.
- **Game Vibes** is part of Omarchy. This game is not affiliated with Omarchy.

## License

The Nekoban code is released under the [MIT license](LICENSE). The levels and the Neko sprites are not covered by it and remain with their authors.

Made by Claudio Drews.
