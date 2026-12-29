# ST Refit Adventure 0.9.8.2-B

Windows x64 tester build • 29 December 2026 • bfedef3

## Getting started

Close Refit and back up **%APPDATA%\ST Refit Adventure** before testing. Extract the complete Windows ZIP into a fresh folder and run **ST Refit Adventure.exe**. You need your own copy of either game. This build shares settings and saves with earlier versions. Use a spare save slot.

The launcher shows the base version 0.9.8.1. Please say **build 0.9.8.2-B** in reports.

## Changes since 0.9.8.2-A

Everything from 0.9.8.2-A is included.

### Star Trek: 25th Anniversary, Hijacked

- Looking at a stunned Elasi guard on the Masada's bridge no longer says that he glares at you (#400). Cereth now has his own recorded lines.
- Spock's and McCoy's scans of the brig follow what happened inside: guards or crewmen who died, or a crew that was freed (#412).
- A bomb that went off in the brig stays gone when you come back (Enhanced, #398).
- The bridge's force field lights up red when hit on kill (Enhanced effects, #256).
- The transporter room's door makes a sound when it closes (#395).
- "He doesn't look to friendly" now reads "too friendly" (#396).

### Star Trek: 25th Anniversary, the Trial

- The cave behind the energy globes is no longer silent once the globes are gone (Enhanced, #393).

### Judgment Rites

- No Man's Land: the giant old man no longer appears in the street (#391). A room's timers no longer run on in the next room, in any mission but Museum Piece, which needs them.
- No Man's Land: the first street's right side is redrawn for wide screens, with a clean tavern roof, wall and pavement (#401).
- No Man's Land: the dots in the sky with Pixel-style colors are much weaker (#349).
- Museum Piece: the room sounds are quieter, 30% instead of 50% (#261).
- Cutscenes have larger stars with Pixel-style effects, so the sky is no longer almost empty on a 4K screen (#411).
- The last scene: the Brassican with the data disc stays visible until the wall covers him (Enhanced, #392), and there is no thin line around people in front of the moving sea and sky (#384).
- After the credits, the stars fade in instead of jumping (Enhanced, #419).

### Both games

- If the game's own files are damaged, a message now says so. Before, nothing opened.
- STARefit.log is written line by line, so it shows how far a failed start got.
- README.txt has a new part, "If the game won't start (Windows)".

## What to test

- Hijacked: stun the guards, kill them, or set off the bomb. Then look at the guards and scan the brig from the corridor.
- No Man's Land's first street on a wide screen, and its sky with Pixel-style colors.
- Judgment Rites cutscenes with Pixel-style effects, above all on a 4K screen.
- The Judgment Rites ending, through the credits to the last menu.
- If an earlier build didn't open on your PC, please try this one and send STARefit.log if it still doesn't.

Automatic checks passed on the packaged game files on Linux. This build has not been started on Windows yet.

## ZIP verification

SHA-256 `727838cb0ef28174bc1a0a3eeeb36651106d87c61b2a8a2d8d1d73eb92d537c4`
