Waves that break at a flat sea's beach: main beside this branch, the same views and wind.

- `main-left-branch-right-11m.png`: from 11 m above the water, along the coast.
- `main-above-branch-below-from-the-sand.png`: from the sand, looking out to sea.
- `branch-11m.gif`: this branch from 11 m, two pictures a second for 4.5 seconds.

**What it shows.** On main, a flat sea without a shore map has no breakers: foam flecks lie on it, and the beach stays dry. On the branch a line of breakers with spray comes in along the whole coast, runs out in foam at the beach and wets the sand. The dark strip dries from its upper edge.

**What still looks wrong.**
- The waves arrive late: for the first part of a run (here about 20 seconds after the level had settled) the sea looks like main's, until the maps of the depths are there. Then they come in all at once.
- Close to shore a thin, dead straight white line shows where a wave starts to break.
- On a small lake (600 m across), which gets no breakers, a dark, sharp-edged strip lies along the water's edge.

**How it was made.** A round island 240 m across that rises 1 in 20, in an open sea 8 m deep, blocks of 0.5 m, 20 m/s wind. NVIDIA RTX Spark laptop, DirectX 12, 1920x1080, the engine's own picture without an upscaler from a graphics card maker. The pictures are cropped or scaled down.

**Commits compared.** Plugin_Water 0e0b444 with Plugin_Voxel bfdb1c5 (main) and Plugin_Water 5d3efba with Plugin_Voxel 73f9e76 (this branch), both in Pulsar-Native 4e385d99c.
