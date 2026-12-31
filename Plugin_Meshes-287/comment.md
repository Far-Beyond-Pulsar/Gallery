**What it shows:** the same painted sphere three times. On the left its material does not use the vertex colours, so it looks as it did before this change. In the middle the material uses them, drawn as an ordinary mesh. On the right, the same drawn by virtual geometry. The two on the right match.

**Scene:** a test sphere painted blue to red, with one point light, from the test `vertex_colours_tint_a_mesh_by_either_path`.

**PC:** no graphics card. Drawn by Mesa's software Vulkan driver (llvmpipe) on Linux.

**Settings:** 256 x 256, shown at twice the size, the default render pipeline.

**Commit:** Plugin_Meshes b914fb3 with Pulsar-Native 5465b13.
