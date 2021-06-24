Includes are special core shaders that contain shared code between different shaders, which all use the `.glsl` file extension This page will document them and their uses.

### fog
Contains two functions, `linear_fog()` and `linear_fog_fade()`. `linear_fog()` tints a pixel based on its passed-in `vertexDistance` value, while `linear_fog_fade()` just passes out how faded a pixel should be.

### light
Contains two functions, `minecraft_mix_light()` and `minecraft_sample_lightmap()`. `minecraft_mix_light()` controls the light of entities and items in the inventory, while `minecraft_sample_lightmap()` controls the light of blocks. `minecraft_mix_light()` does not seem to use any lightmap data, however `minecraft_sample_lightmap()` does. Two values are passed into `minecraft_sample_lightmap()`: the `lightMap` and the `uv`. `lightMap` is a sampler2D that holds all of the color data of the lightmap, and `uv` contains the light level. The x value of `uv` is the block light times 16, and the y value is the sky light times 16.

### matrix
Contains one function: `mat2_rotate_z()`, which rotates a `mat2` variable on its z-axis. Doesn't seem to be used in vanilla.

### projection
Contains one function: `projection_from_position()`, which when tested on `rendertype_solid`, quartered the size of every solid block on the x and y axis. Doesn't seem to be used in vanilla.