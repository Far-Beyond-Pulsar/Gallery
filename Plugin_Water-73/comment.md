Spray where waves break at a planet's beach: main beside this branch, the same view and wind.

- `main-left-branch-right.png`: one moment from 3.7 m above the sand.
- `main-left-branch-right.gif`: the same view for 10 seconds.

**What it shows.** On main, waves break at a planet's beach without any spray. On the branch a torn mist rises over the breaking wave and thins out.

**What still looks wrong.**
- On a big wave the mist is a little too solid, and at one side it ends abruptly.
- On small waves it comes in separate small puffs.
- Drops very close to the camera are plain round or oval dots.

**How it was made.** A voxel planet with 20 m/s wind, 3.7 m above the beach, looking out to sea. NVIDIA GeForce RTX 4090, Vulkan, 1920x1080, the engine's own picture without an upscaler from a graphics card maker. The GIF is cropped and scaled down.

**Commits compared.** Plugin_Water 3fdaa5d (main) and c41d563 (this branch), both in Pulsar-Native 334a3f467. Since then main was merged into the branch, and one commit (1906713) changed the spray on shores with an authored map, which this view does not have.
