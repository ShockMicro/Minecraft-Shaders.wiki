A few utilities for light.

### Everything uses `minecraft_sample_lightmap()`
Some things in vanilla (such as entities, text on signs, particles) don't use the lightmap function for determining its actual lighting, instead opting for a `texelFetch()` with the same parameters. This utility changes that, shouldn't impact vanilla rendering. [Link on repository](https://github.com/ShockMicro/Minecraft-Shaders/tree/main/utilities/Light/Everything%20uses%20minecraft_sample_lightmap())

### Block and Skylight Uniforms
It's annoying to have to divide by 16 every time you want to check the light level, so this utility adds 2 float variables in `light.glsl` that do it for you. [Link on repository](https://github.com/ShockMicro/Minecraft-Shaders/tree/main/utilities/Light/Block%20and%20Skylight%20Uniforms)