**What it shows:** dark metal boxes with thin flat bevels, seen from 150 m. Before, single white pixels appear where a bevel is thinner than a pixel. After, the same bevels are faint lines. The whole picture has 22 such dots before and 0 after. A few larger faces shine in both pictures, as they should.

**Scene:** the test scene `distant_bevels`, 325 boxes of 2 m with 4 cm bevels and one sun. The view is the middle of the picture, enlarged four times without smoothing.

**PC:** software Vulkan on Linux, no graphics card. An RTX 4090 gives the same count with Vulkan and DirectX 12.

**Settings:** 640x360, the deferred frame without TSR or FXAA.

**Commit:** made while this pull request was being written, with the same bevel shader as it has now. Before is the same build with the stored bevel data left out.
