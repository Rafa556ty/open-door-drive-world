# Architecture

- Preserve the original standalone Three.js client in public/game, mounted by the TanStack home route. Why: importing the existing game must retain its modes, assets and controls.
- The game is built on three.js with the `3d-game` skill. Before any change to the game, its rendering or its performance, small fixes included, read that skill when it is in your skill list. Why: flicker, freezes and lag in a three.js scene have causes that the obvious fix misses.
