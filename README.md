# Arcade After Hours — JavaScript Assignment 04

CSC 6370 graduate track · Fall 2026. This is an AI-assisted implementation reference. The assignment requires student-authored logic, evidence, and explanation and specifically prohibits turning in an AI-generated full solution as one's own work. Review, adapt, test, and follow the course AI-use policy before submitting.

## Project files

- `index.html` / `guess.js`: guessing game, integer checks, clock, sound, 10-attempt default, optional adaptive guesses across rounds.
- `memory.html` / `memory.js`: picture-card matching, 8/10/12 pairs, timed preview, overtime, scoring, top-five ranking, persistent achievements, adaptive timing, image upload, theme.
- `assets/*.svg`: twelve locally stored animal picture tiles.
- `styles.css`: responsive day/night design.
- `evidence/TESTING_AND_REFLECTION.md`: truthful test and reflection worksheet — do not fabricate results.

## Game rules

Guessing game: 1–100 inclusive. Invalid numbers do not cost attempts; valid repeats do. Solve or exhaust guesses to start a fresh secret. Adaptive mode adjusts *future* round limits after repeated fast wins/losses (7–12 attempts).

Memory: preview Easy 3 s, Medium 5 s, Hard 8 s. Time limits 8 pairs = 120 s; 10 = 150 s; 12 = 180 s. Matching pair +10; failed match −5. Every full overtime second −1. Select a pair, wait for mismatched cards to close, finish all pairs and optionally type a name. Empty name becomes Anonymous. A five-entry leaderboard uses localStorage, highest first, older entry wins ties. Adaptive memory mode awards +5 s after a high mismatch rate or deducts 3 s after consistently accurate matches, evaluated every three matched pairs. Achievements persist in localStorage. Custom pictures must be 8–12 image files at up to 2 MB each; selected image files are held in the browser tab and used for the next game only.

## CODD publishing

After **you finish your own testing and adaptations**, from your Mac Downloads directory:

```bash
scp -r arcade_after_hours_complete mchalasani1@codd.cs.gsu.edu:~/public_html/Web/HW/
ssh mchalasani1@codd.cs.gsu.edu
cd ~/public_html/Web/HW
mv arcade_after_hours_complete assignment04
chmod -R a+rX assignment04
```

If `assignment04` already exists, update it rather than running the `mv` command. Submit only the verified Part A URL in iCollege: `https://codd.cs.gsu.edu/~mchalasani1/Web/HW/assignment04/index.html`. Link Part A from the Homework section of your course website. Attach evidence only if requested. Deadline November 30, 2026 at 11:59 PM EST, unless iCollege states otherwise.

## Limitations

Leaderboard and achievements are stored **per browser and device**, and do not synchronize. Custom images are temporary. Timer state is not persisted through reloads. Adaptive difficulty is a simple transparent heuristic, not machine learning.
