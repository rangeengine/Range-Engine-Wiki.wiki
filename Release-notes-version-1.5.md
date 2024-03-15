![Release_Banner](https://github.com/rangeengine/Range-Engine-Wiki/assets/35436445/e6484faa-1164-4ba0-8f47-f06aa59f5c54)

# Changes in Range Game Engine 1.5

## New Sky shader

The engine received several changes regarding the sky, now it supports sun as well.

<img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.5/skyshader.gif?raw=true" width=80% height=80%>

To have the sun in the sky just add the sun light of your scene in world_sun.

<img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.5/WorldSun.webp" width=20% height=20%>

In the world options new options were added to control the sky shader: **Sun Size** and **Turbidity**.

Now the sky also has the **Nadir** color, and **Ground Color** controls the influence of color on the sky.

<img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.5/world.webp" width=20% height=20%>

## Custom Mouse Cursor

Added Custom Mouse Cursor support, it is no longer necessary to use other methods to create a custom cursor.

<img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.5/MouseCursor_Demo.gif" width=50% height=50%>

The way to use it is very easy, Add the place where the cursor image is located, just below there are 3 options: **Cursor Size**, **Cursor Offset X and Y**.

Cursor offset creates an offset on the image for you to adjust the mouse pointer.

<img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.5/mousecursor.webp" width=20% height=20%>

## GameObject Tasks

This tab is intended for object optimization.
The convert option checks if the object will be converted to game mode, if it is disabled the object will not be converted, improving loading time. it is recommended to disable this option in replica objects that are working in the inactive scene. or objects that you are not going to use in the game.

<img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.5/convertgameobject.webp" width=40% height=40%>

## Ignore Exit Key

Now there is an option to remove the use of the exit key, check this option when releasing the game, preventing the player from accidentally pressing the exit key and closing the game.

<img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.5/ignoreexitkey.webp" width=40% height=40%>

Preview Note: It is planned that this function go to range armor too.

## Sound Updates

Now Range Engine has a new version of the audio system, the entire system has been updated, delivering performance improvements and new possibilities that will be exposed in the API soon.

### Game Engine Speaker

Added full support for game mode speaker objects, we recommend using them to add in-game sounds.

![Screenshot_22](https://github.com/rangeengine/Range-Engine-Wiki/assets/35436445/56cdcb4a-575f-441f-aea5-e64d80b95167)

The speaker also received new options to control the sounds.

![Screenshot_23](https://github.com/rangeengine/Range-Engine-Wiki/assets/35436445/40afba06-9904-47e4-98cd-14967aa835a8)

Preview Notes: There are still pending improvements/additions to the audio system.

## Awake Function to Python Components

This new function is useful for registering variables that you want to make sure they are available in start() and update().
A good way to use it is to use the addScene() function, the newly added scene can only be accessed in the next frame, now just call addScene in the awake function and then the added scene will be available in start() or update().

<img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.5/awakefunction.webp" width=50% height=50%>

## Planar Manipulators

new manipulators, making it easier to move and scale in other directions

![NewManipulators](https://github.com/rangeengine/Range-Engine-Wiki/assets/35436445/4e8e6750-83d7-470c-ad62-39e974b36736)

## Foliage Shader

Now the engine has a foliage shader! The advantages of using it is that the foliage shader is via the GPU, delivering the maximum possible performance. in addition to being quick and easy to configure in any object.

![FoliageShaderDemo](https://github.com/rangeengine/Range-Engine-Wiki/assets/35436445/16a239fc-2f98-45de-8d17-d45b43d2d9f7)

Foliage Strength is the strength of movement.
Foliage Turbulence is a movement speed.
Randomized foliage randomizes the position of each vertex.

Preview Note: Foliage Shader still has plans to be improved.

## Realtime Viewport Nodes

Viewport now supports real-time viewing of nodes.

![Viewport Nodes](https://github.com/rangeengine/Range-Engine-Wiki/assets/35436445/5a55e0b8-a0d5-4bea-bc1c-0f7e3ca10ca4)

It helps to improve development time, see changes without having to start the game.

![Screenshot_20](https://github.com/rangeengine/Range-Engine-Wiki/assets/35436445/4c75615f-b993-4539-ab85-097fa1ba7c4b)

***

## Blender renamed to RangeEngine

The name **blender** and **blenderplayer** were renamed internally, now called **RangeEngine** and **RangeRuntime**.

![BtoRange](https://github.com/rangeengine/Range-Engine-Wiki/assets/35436445/4274788f-ea35-48f1-8702-52a8f4837a06)

## New import Range

**import bge** has been deprecated, this helps to change the engine identity and in some cases the licensing of the scripts

To update your scripts, the change is very simple, rename **bge** to **Range**.
**from bge import * ** --> **from Range import * **
You can replace **import bge** to **import Range** using the replace tool in Range Text-Editor or use the refactor in your external editor.

![importRange](https://github.com/rangeengine/Range-Engine-Wiki/assets/35436445/bc493fdc-4b91-4050-854a-82f452892943)

## Debug Mode code redesign and more

The debug mode has been redesigned to improve performance, user handling and future updates of the tool.
New functions have been added/modified:

* F1 -> Mouse Control.
* F2 -> Hide/Unhide Debug Mode.

In addition, the old profile was completely removed from the engine and rewritten for debug mode, with better performance and new options such as editing properties in real time.

![DebugMode2](https://github.com/rangeengine/Range-Engine-Wiki/assets/35436445/7e0febc1-213a-4118-b287-c2b31344a689)

A new profile option has been added to help find objects that are costly to game performance in more detail.
![AdvProf](https://github.com/rangeengine/Range-Engine-Wiki/assets/35436445/10b27688-0420-40e5-8bf9-ad17f26766ad)

## Speakers updates

The speakers still continue to receive internal updates and in the future they will support new features. a new visual callback has been added to it, to see the normal distance for the sound.

<img src="https://github.com/rangeengine/Range-Engine-Wiki/assets/35436445/130d2669-8550-4b76-9b85-df581a18fd50" width=50% height=50%>

## Lamp Textures

Added support for textures in point lamp and sun.

<img src="https://github.com/rangeengine/Range-Engine-Wiki/assets/35436445/1cb57619-2aa2-4a01-87d7-1380aabf92a7" width=50% height=50%>

## Area Lamp Roughness

Added support for roughness in area lamp.

<img src="https://github.com/rangeengine/Range-Engine-Wiki/assets/35436445/d9d8f12d-61b7-463d-8a93-03cdf7c7d8d4" width=50% height=50%>

## Support for ORM textures

In a PNG image, for example, we can have 4 types of channels (Red, Green, Blue and Alpha) and with this we can take advantage of these channels to pass simple mappings.

<img src="https://github.com/rangeengine/Range-Engine-Wiki/assets/35436445/b91abbc4-0074-416d-8299-e161194136d5" width=50% height=50%>

This texture is composed of the use of 3 different types of maps in just one image:

<img src="https://github.com/rangeengine/Range-Engine-Wiki/assets/35436445/8c5dc75b-650c-4772-9b54-20456844fce3" width=50% height=50%>

The combination of these 3 images in each texture channel forms an ORM Texture.

![Screenshot_13](https://github.com/rangeengine/Range-Engine-Wiki/assets/35436445/964f66a3-4e0d-457d-91a8-44fdc4efd15a)

To configure ORM in your material, follow the steps:

![GIF 25-11-2023 02-28-00](https://github.com/rangeengine/Range-Engine-Wiki/assets/35436445/53fe3b30-b239-4adb-a29c-e6f8430eb78b)

[Download Here](https://drive.google.com/file/d/1Cvhu6DE9wPg9oerWAb9GWqIG-JdLVNRC/view?usp=sharing) an example file.

ORM textures consume less memory and are faster compared to traditional approaches.

<img src="https://github.com/rangeengine/Range-Engine-Wiki/assets/35436445/b2c62ddb-321c-4bee-8106-bb63044a8bf1" width=50% height=50%>

## Shaders changes
- GLSL cleanup (see [bbfed04](https://github.com/rangeengine/Range-Engine/commit/bbfed04))
- Independent Environment Lighting (see [176b58f](https://github.com/rangeengine/Range-Engine/commit/176b58f))
- Ward Specular Anisotropy (see [1e99292](https://github.com/rangeengine/Range-Engine/commit/1e99292))
- Refactor Blinn Specular Code (see [09f758e](https://github.com/rangeengine/Range-Engine/commit/09f758e))
- Texture influence options (see [188bd1f](https://github.com/rangeengine/Range-Engine/commit/188bd1f))
***
- Use Roughness on more Specular shaders (see [6a37a8b](https://github.com/rangeengine/Range-Engine/commit/6a37a8b))
- Restore Ambient equation to original (see [2f1801d](https://github.com/rangeengine/Range-Engine/commit/2f1801d))
- Refraction and IBL code refactoring (see [1973c73](https://github.com/rangeengine/Range-Engine/commit/1973c73))
- Hemi Lamp Shaders (see [0d93269](https://github.com/rangeengine/Range-Engine/commit/0d93269))
- Diffuse Fresnel, Lamp Refraction, Turbidity (see [80e8b5e](https://github.com/rangeengine/Range-Engine/commit/80e8b5e))
- Difuse Warp, Unify diffuse parameters (see [cb7977d](https://github.com/rangeengine/Range-Engine/commit/cb7977d))
- Minnaert with more controls (see [6e28e67](https://github.com/rangeengine/Range-Engine/commit/6e28e67))

## Misc changes

- Update Eigen3 to 3.4.0 from BF now (see [00d2ca3](https://github.com/rangeengine/Range-Engine/commit/00d2ca3))
- Speaker: Make distance_reference update the viewport (see [1c81f0f](https://github.com/rangeengine/Range-Engine/commit/1c81f0f))
- Change wireframe width (see [13f5fad](https://github.com/rangeengine/Range-Engine/commit/13f5fad))
- Remove old BGE Profiler (see [fa51133](https://github.com/rangeengine/Range-Engine/commit/fa51133))
- Update C++11 Standard to C++17 (see [b4cfe11](https://github.com/rangeengine/Range-Engine/commit/b4cfe11) and [98e1002](https://github.com/rangeengine/Range-Engine/commit/98e1002))
- Remove BLENDER_SORTED_LIBS (see [a3d9f8b](https://github.com/rangeengine/Range-Engine/commit/a3d9f8b),
[b0a729d](https://github.com/rangeengine/Range-Engine/commit/b0a729d) and
[5e476eb](https://github.com/rangeengine/Range-Engine/commit/5e476eb))
***
- Change grid width (see [a739c9f](https://github.com/rangeengine/Range-Engine/commit/a739c9f))
- View3DIcons: Improve icon rotation calculation (see [94f88b5](https://github.com/rangeengine/Range-Engine/commit/94f88b5))
- View3DIcons: Fixes, Improved loading and new script icon (see [fe189a3](https://github.com/rangeengine/Range-Engine/commit/fe189a3))
- Update Libs and Dynamic Runtime (see [3af426f](https://github.com/rangeengine/Range-Engine/commit/3af426f))
- Add OPUS support (see [4a51902](https://github.com/rangeengine/Range-Engine/commit/4a51902))
- UI: Improve view3D header and popover fixes (see [6fc5d36](https://github.com/rangeengine/Range-Engine/commit/6fc5d36))
- UI: move object selector into 3D view (see [9d2062e](https://github.com/rangeengine/Range-Engine/commit/9d2062e))
- Add multi-dimensional array conversion utility functions (see [2bf208d](https://github.com/rangeengine/Range-Engine/commit/2bf208d))
- Text Editor: add missing highlighted "case" statement (see [e2868a5](https://github.com/rangeengine/Range-Engine/commit/e2868a5))

## Bug Fixes
- Fix cannot open rasec files again (see [e5f1347](https://github.com/rangeengine/Range-Engine/commit/e5f1347))
- Fix object mirror crash (see [2c06b51](https://github.com/rangeengine/Range-Engine/commit/2c06b51))
- Fix FrameTime manager and more (see [88217d0](https://github.com/rangeengine/Range-Engine/commit/88217d0))
- Fix panel-type re-registration with parents (see [29d0cfe](https://github.com/rangeengine/Range-Engine/commit/29d0cfe))
***
- Fix panel-type re-registration with parents (see [29d0cfe](https://github.com/rangeengine/Range-Engine/commit/29d0cfe))
- Fix lod object generate (see [3ba6993](https://github.com/rangeengine/Range-Engine/commit/3ba6993))
- Fix Range Player build (see [7dce332](https://github.com/rangeengine/Range-Engine/commit/7dce332))
- Fix World MipMapping (see [fcbb86f](https://github.com/rangeengine/Range-Engine/commit/fcbb86f))
- Fix Remove function redundant prefix (see [6e4fac1](https://github.com/rangeengine/Range-Engine/commit/6e4fac1))
- Fix Missing header for size_t (see [96ab93e](https://github.com/rangeengine/Range-Engine/commit/96ab93e))
- Fix Scrollbar size on text editor (see [456eb0d](https://github.com/rangeengine/Range-Engine/commit/456eb0d))
***
