# Project status and recovery checklist

Audit date: 2026-12-29. Status is based on GitHub source inspection only; **no desktop GUI or end-to-end execution has been verified**.

## Existing in this repository

- **CLI / simple:** Hello World, number guessing, choose-your-own-adventure, rune divination.
- **Occult tools:** Gematria (requires NLTK corpus and Colorama), sigil generation (Matplotlib and NumPy).
- **Desktop/graphics:** birth chart, Platonic solids, geocentric solar-system visualization, temple animation, button experiment, image-bouncing demo.

## Known technical issues

- `astronomy-astrology/birth_chart.py` attempts to initialize Pygame audio at startup, and references `Music Is Math.mp3` (not included). Astronomy/zodiac transformations and timezone handling require correction and verification before any accuracy claims.
- `visualizations/platonic_solids.py` has manually specified polyhedral faces, some apparently incomplete or inconsistently ordered. Verify geometry before presenting as a precise reference.
- `astronomy-astrology/geocentric.py` is a schematic animation with arbitrary orbits, not a historically or astronomically accurate geocentric model.
- `esoterica/gematria.py` downloads the NLTK `words` dataset during execution. Consider making the dataset setup explicit and caching/pre-indexing matching words.
- `esoterica/sigil_generator.py` uses random point placement and can fail on an empty reduced intent; add validation and reproducible seeding.
- `games/screen_game.py` must be run with the asset path resolved from the repository root; the source currently refers to a former root-level image path. Update the path resolver in a separate fix.
- Some graphical demos lack automated tests and platform-specific installation notes.

## Previously discussed projects absent from GitHub source

- ASCII / Matrix-rain / spinning-cube terminal visualizer.
- Kokoro text-to-speech automation.
- Subtitle/caption conversion utility.
- Weather-driven Miami aesthetic ASCII dashboard.
- Later birth-chart GUI iterations (such as `birthChart2.py`, if separately saved).

These are **recovery candidates, not claimed uploads**. Obtain the actual source from local backups or earlier chats before adding a new version. Avoid substituting unverified reconstructed code for original historical snapshots.

## Related public repositories

- [Dating Tracker](https://github.com/ant1bliss/Dating-Tracker): its own `DatingTracker.py` exists.
- [Vril Flight](https://github.com/ant1bliss/Vril-Flight): empty at audit.
- [ALIYAH](https://github.com/ant1bliss/ALIYAH): empty at audit.

## Recommended next pass

1. Recover missing source and versions from local folders / conversation files.
2. Add focused unit tests for non-GUI logic and smoke-test each GUI on a desktop.
3. Fix asset handling, input validation, and astronomical accuracy with separate commits.
4. Add screenshots captured from working programs and tag verified releases.
