**What it shows.** The sixth frame after opening a planet with a sea, before any ground has loaded. On main (`main.png`) the sea already covers an empty planet. With this change (`branch.png`) the sea waits, and only the plain ball of the atmosphere shows. The ground is not in either picture: the software renderer crashed before it loaded, in both runs, so these pictures do not show the sea arriving with the ground.

**Scene.** The example `voxel_sea`, seen from outside the planet, in the editor's viewport with its grid.

**PC.** A Linux machine without a graphics card: Mesa's software renderer (lavapipe), Vulkan.

**Settings.** 320 x 192, the default pipeline, debug build.

**Commits.** `branch.png`: Pulsar-Native 088657340 with Plugin_Voxel 629514d and Plugin_Water eb3b2c8. `main.png`: the same Pulsar-Native commit with Plugin_Voxel 3f1983b and Plugin_Water cb42c8a, where neither plugin has the change.
