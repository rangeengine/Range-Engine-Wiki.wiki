![](https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.6rev1/RangeEngine1.6Rev1.png)

# Changes in Range Game Engine 1.6 Rev2

## Borderless Window Support

<img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.6rev1/DebugMode.gif" width=75% height=75%>

## New UV Grid plus

<img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.6rev1/CSM_Show.gif" width=75% height=75%>

## Range Shader Library for custom shaders

```glsl
// Simulates UV coordinate offset to create parallax effect (depth in textures).
vec2 getParallax(sampler2D tex, vec2 uv, float steps, float strength)

// Computes the normal of a vertex from its position (often used for lighting).
vec3 computeNormal(vec3 vert)

// Applies a normal map to the base normal, adjusting its intensity.
vec3 normalMap(vec3 normal, float strength)

// Samples from a sprite sheet divided into columns and rows, selecting a specific frame.
vec4 textureSprite(sampler2D tex, vec2 uv, int cols, int rows, float frame)

// Samples texture using spherical mapping (useful for reflections and environment maps).
vec4 textureSpherical(sampler2D tex, vec3 dir)

// Applies a matcap (material capture) texture, simulating surface reflections.
vec4 textureMatcap(sampler2D tex, vec3 dir)

// Blends projections on 3 axes (X, Y, Z) to map a texture onto objects without UVs.
vec4 textureTriplanar(sampler2D tex, vec3 pos, float shap)

// Extracts height/derivative information from a texture to simulate bump mapping.
vec3 textureBump(sampler2D tex, vec2 uv)

// Samples a cubemap texture, often used for reflections or skyboxes.
vec4 textureCube(sampler2D tex, vec3 dir)

// Applies dithering to transparency (alpha) to smooth transitions and avoid banding.
void alphaDither(float ap)

```
## Add OBJECT_COLOR in Vertex stage
## Mipmap per texture
## RecastNavigation Update

# Misc additions
Added "debug" option for rayCastTo (see [4931893](https://github.com/rangeengine/Range-Engine/commit/4931893))

New Dither 16x16 for penumbra shadows (see [2faf0bb](https://github.com/rangeengine/Range-Engine/commit/2faf0bb))

Sun Size for Dynamic Sky (see [2faf0bb](https://github.com/rangeengine/Range-Engine/commit/2faf0bb))

## Bug Fixes
- Fix penumbra shadow box (see [c936095](https://github.com/rangeengine/Range-Engine/commit/c936095))
- Fix Animation are not affected by timescale (see [39590da](https://github.com/rangeengine/Range-Engine/commit/39590da))
- Fix AnimationEvents multi-layer actions (see [5588cd7](https://github.com/rangeengine/Range-Engine/commit/5588cd7))
- Fix crash with replicated objects (see [63f92ed](https://github.com/rangeengine/Range-Engine/commit/63f92ed))
- Fix saveGlobalDict (see [35293e8](https://github.com/rangeengine/Range-Engine/commit/35293e8))
- Fix crash loadGlobalDict in Runtime (see [0085c71](https://github.com/rangeengine/Range-Engine/commit/0085c71))