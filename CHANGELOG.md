# ST Refit Adventure 0.9.8.2-D

Windows x64 tester build • 30 December 2026 • f208f28

## Getting started

Close Refit and back up **%APPDATA%\ST Refit Adventure** before testing. Extract the complete Windows ZIP into a fresh folder and run **ST Refit Adventure.exe**. You need your own copy of either game. This build shares settings and saves with earlier versions. Use a spare save slot.

The launcher shows the base version 0.9.8.1. Please say **build 0.9.8.2-D** in reports.

## Changes since 0.9.8.2-C

Everything from 0.9.8.2-C is included.

### Star Trek: 25th Anniversary

- **Vengeance:** Sickbay's doors opened onto plain black. They now show the ship's corridor. Walk out of Sickbay to see it (CD version, Enhanced).
- **The Feathered Serpent:** Sulu refused navigation with "We're under attack" while the Klingon ship was only circling. That was our mistake; he now says his line from the original. Ask for navigation before the fight starts. Once it does, "under attack" is right.

### Judgment Rites

- **Voids:** Kirk stopped short of the bridge's turbolift door, because the original never waited for him to get there. Now it does. Click the door a second time, from far across the bridge.
- **Ending, fade to the credits:** it flickered and never went fully black, because the game was still brightening the picture after the last conversation. Any cutscene right after a conversation is fixed too.
- **Ending, last scene:** bits of sky and wall covered the Brassican as he walked behind the wall. We redrew those edges by hand (Enhanced).
- **Final menu:** the stars flew away from you, but toward you in the credits. Now both come toward you (Enhanced).
- **Federation opening:** the Alexander's fly-by sound played before she reached the camera, as in the original. It's now 0.6 seconds later, to match (Enhanced).

### Both games

- **PCs where the game wouldn't open:** if Vulkan is missing (usually a broken graphics driver), the game tried Direct3D 12, which fails on older Windows 10. It now uses OpenGL, a simpler mode, and the start screen says so. Some 3D effects may be missing; reinstalling the driver may bring them back. We haven't been able to try this on Windows yet.

All eight 25th Anniversary missions and the checks for the changes above passed on the packaged game files on Linux. This build has not been started on Windows yet, and the OpenGL mode has only been tried on the start screen.

## ZIP verification

SHA-256 `55c839f0432a426e6bde349952e145356d62222641bc8985720a4ec8f94e9acf`
