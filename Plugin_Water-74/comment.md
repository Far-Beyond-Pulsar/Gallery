Wet sand where waves run up a planet's beach.

- `wave-runs-up-then-dark-strip.png`: above, a wave has run up the sand; below, 3 seconds later, the strip that it left dark.
- `wet-sand-12-seconds.gif`: the same view for 12 seconds.

**What it shows.** A thin sheet of water with a little foam at its front runs up the beach and drains away. The sand where it was stays about a fifth darker than the dry sand, with a visible edge that fades as it dries.

**What still looks wrong.**
- The foam at the front of the sheet has straight, angular edges in places.
- A flat turquoise patch with a hard edge lies at the water's edge.
- The sheet hardly shines, so the sand looks damp rather than under water.

**How it was made.** A voxel planet with 20 m/s wind, 3.7 m above the beach, looking out to sea. NVIDIA RTX Spark laptop, DirectX 12, 1920x1080, the engine's own picture without an upscaler from a graphics card maker. The GIF is cropped and scaled down.

**Commits.** Plugin_Water 14ff38d (this branch) with Plugin_Voxel 73f9e76, in Pulsar-Native 4e385d99c.
