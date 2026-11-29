# Changelog

## 1.1.0

- Relay: spamming the same animation fast keeps every pop's own grade. A late log line could flip a pop to the grade from two pops back, and two pops under a second apart could show up as one.
- Relay: switching playlists no longer moves your last jump into the new playlist's pack.
- "Back to the defaults" on SETTINGS resets how the overlay looks and nothing else: the pop grade cutoffs learnt from your pops stay.
- Pop Butler, a second module that lifts lazy flip pops, is still being built and is not in this version. It ships as a later update.

## 1.0.0

- First release, with one module, Pop Grader: the trick, the Animator Studio animation and its pack, and the pop grade in a corner of the screen.
- F2 page with MODULES (each module's switch), SETTINGS, HISTORY (the last 10 jumps, the newest one open) and MISC.
- Needs the Pop Doctor relay (Node.js) running beside the game. The relay runs on Windows, Linux and Mac, finds the game by itself and follows it if you have two installs.
