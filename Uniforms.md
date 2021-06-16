# Core Uniforms
This page lists and attempts to describe all uniforms used in core shaders

### GameTime
GameTime increments indefinitely in core shaders. It seems to be synchronized with the server and thus between players. This can be observed by lagging the server. It has been observed that `fract(GameTime * 1200)` loops around roughly each second.

### Fog
#### FogColor
`FogColor` determines the color of the fog displayed usually at the edges of render distance or under lava. The alpha of FogColor determines the density of the fog.
#### FogStart
`FogStart` determines (presumably in blocks) where the start of the fog begins. It has been observed that the lower `FogStart` is the more tinted the screen becomes corresponding to `FogColor`.
#### FogEnd
`FogEnd` determines the end of the fog.