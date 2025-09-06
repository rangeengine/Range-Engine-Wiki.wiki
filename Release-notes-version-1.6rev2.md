![](https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.6rev1/RangeEngine1.6Rev1.png)

# Changes in Range Game Engine 1.6 Rev2

## Borderless Window Support

<img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.6rev1/DebugMode.gif" width=75% height=75%>

## New UV Grid plus

<img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.6rev1/CSM_Show.gif" width=75% height=75%>

## Range Shader Library for custom shaders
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