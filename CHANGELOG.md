# ST Refit Adventure: test build for the phaser crash (issue #321)
Windows x64, 26 December 2026, b3660f1

This is test build 0.9.8.1-A with one change: weapon effects and sensor static are now
drawn by small shaders of their own, to stop the crash to the desktop on NVIDIA cards.
They should look exactly as before. The launcher shows the base version 0.9.8.

How to test:
1. Extract the whole zip into a fresh folder and run "ST Refit Adventure.exe" normally,
   without the Direct3D 12 option.
2. Turn "Show-style weapons" and "Enhanced sensor static" back on.
3. Play the first simulated battle: fire phasers and torpedoes, and let the enemy hit you
   until static shows on the viewscreen.

This build shares settings and saves with your other versions. Use a spare save slot.
