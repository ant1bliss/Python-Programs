# Python Programs · ant1bliss

An archive of creative-coding experiments exploring **esotericism, astronomy, interactive art, and small games**. These projects span early programming exercises through graphical prototypes. All original files remain available in the repository's Git history; the source files in this collection retain their original logic unless the changelog explicitly describes a change.

## Project index

| Project | Location | What it does |
| --- | --- | --- |
| Gematria Calculator 2077 | [esoterica/gematria.py](esoterica/gematria.py) | English ordinal (A=1…Z=26) letter-number calculator with dictionary matches. |
| Rune Divination | [esoterica/rune_divination.py](esoterica/rune_divination.py) | Random Elder Futhark rune and interpretation. |
| Sigil Generator | [esoterica/sigil_generator.py](esoterica/sigil_generator.py) | Procedural lines derived from reduced intent text. |
| Birth Chart Generator | [astronomy-astrology/birth_chart.py](astronomy-astrology/birth_chart.py) | Tkinter / PyEphem charting prototype. **Experimental:** timezone conversion and zodiac calculations need review. |
| Geocentric Visualization | [astronomy-astrology/geocentric.py](astronomy-astrology/geocentric.py) | OpenGL conceptual planetary animation (not a scientific ephemeris). |
| Platonic Solids | [visualizations/platonic_solids.py](visualizations/platonic_solids.py) | Matplotlib 3D solids gallery; geometry needs verification. |
| Temple Visualization | [visualizations/temple.py](visualizations/temple.py) | OpenGL temple scene and scrolling Biblical prophecies. |
| Bouncing Image | [games/screen_game.py](games/screen_game.py) | Pygame image animation. |
| Number Guessing | [games/number_guessing_game.py](games/number_guessing_game.py) | Number-guessing CLI game. |
| Choose Your Own Adventure | [games/choose_your_own_adventure_game.py](games/choose_your_own_adventure_game.py) | Short branching CLI game. |
| Button Game | [games/button_game.py](games/button_game.py) | Small Tkinter button experiment. |
| Hello World | [basics/hello_world.py](basics/hello_world.py) | First steps with Python. |

## Other repositories

- [Dating Tracker](https://github.com/ant1bliss/Dating-Tracker) — separate Python application, retained in its own repository.
- [Vril Flight](https://github.com/ant1bliss/Vril-Flight) — newer game repository; **source not yet present on GitHub** at last audit.
- [ALIYAH](https://github.com/ant1bliss/ALIYAH) — Kabbalistic game repository; **source not yet present on GitHub** at last audit.

## Getting started

Use Python 3.10+ and install optional packages relevant to the script you want to run. From the repository root:

```bash
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# macOS / Linux: source .venv/bin/activate
python -m pip install -r requirements.txt
python esoterica/rune_divination.py
```

The repository is a **collection of independent experiments**, so the entire dependency list is optional for lighter scripts. GUI and OpenGL projects require a local desktop environment. The birth-chart script expects an external MP3 file that has not been committed; startup may fail until the audio handling is revised. The image-bouncing demo uses [assets/steve_buscemi.jpg](assets/steve_buscemi.jpg). See [PROJECT_STATUS.md](PROJECT_STATUS.md) for known issues and missing projects.

## Preservation and versions

- All previous snapshots are retained in Git commit history.
- This structure groups programs by subject and gives them predictable paths; no project is claimed as production-ready.
- The original filenames can be recovered from historical commits.
- Contributions and fixes should be made in separate, reviewable commits and tested before releases are tagged.

*Creative software experiments by ant1bliss.*
