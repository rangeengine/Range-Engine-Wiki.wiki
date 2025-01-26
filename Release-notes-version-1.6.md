![](https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.6/RangeEngine1.6.png)

# Changes in Range Game Engine 1.6

## New Physically Based Sky Shader

A new PBR-based sky rendering system was added to the engine with more accurate simulation of light scattering (Rayleigh and Mie), resulting in smooth, realistic gradients, as seen in sunrises and sunsets.

<img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.6/NewSky.gif" width=75% height=50%>

Stars were also introduced:

<img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.6/NewSkyStars.gif" width=75% height=50%>

They will be present in the new sky and the old one, you can return to the old sky by disabling the "Atmospheric Sky" option

<img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.6/AtmosphericSky.gif" width=75% height=50%>

Sky interaction has also been improved on objects, giving a significant visual improvement.

Before            |  After
:-------------------------:|:-------------------------:
<img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.6/Old_Sky_reflec_ob.gif" width=55% height=55%>  |  <img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.6/New_Sky_reflec.gif" width=50% height=50%>

## Atmospheric Height Fog

Height Fog was introduced to the engine, the behavior of fog is influenced by height and depth.

<img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.6/HeightFog.png" width=50% height=50%>

## Post Processing Shaders

Now we have post-processing shaders integrated into the engine, it works both in the viewport and in game mode! no more testing the game to see if it looks good or not.

Bloom            |  Screen Space Reflections
:-------------------------:|:-------------------------:
<img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.6/bloom.png" width=75% height=75%>  |  <img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.6/ssr.png" width=75% height=75%>

Tonemap            |  Light Scattering        |  Ambient Occlusion
:-------------------------:|:-------------------------:|:-------------------------:
<img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.6/tonemaps.png" width=80% height=80%>  |  <img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.6/lightscattering.png" width=80% height=80%> |  <img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.6/ao.png" width=80% height=80%>

<img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.6/shaders_loc.gif" width=25% height=25%>

## Viewport Custom Shaders

Finally, it is now possible to apply custom shaders to Range materials, this opens up a huge window of possibilities.

< | >
:-------------------------:|:-------------------------:
<img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.6/RayMarching02.gif" width=60% height=60%> | <img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.6/RayMarching01.gif" width=75% height=75%>
_Created by Shane from [shadertoy](https://www.shadertoy.com/view/ltSSWD)._

## Foliage Shader Improved

Previously the foliage shader was designed for the movement of tree leaves, using it on grass and bushes could cause strange behavior. That's why a new option for grass has now been added. In addition to the movement, it has been improved with noise.

<img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.6/FoliageShader.gif" width=75% height=75%>

## New Emit Shading

Previously, any true emission color was simply the diffuse color emitted again, and the emission influence of a texture affected only the emission intensity.

Now, the emission influence of a texture controls whether its rgb values are added to the material after lighting and shadow stage, allowing for independent (from diffuse) color emission.

Before            |  After
:-------------------------:|:-------------------------:
<img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.6/NewEmit_Old.gif" width=75% height=75%>  |  <img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.6/NewEmit_New.gif" width=75% height=75%>

_Note: The old behavior still can be achieved with 'RGB to Intensity' options._

## Custom Collider

Custom Collider allows you to swap the collision mesh for another object, without actually having to duplicate it.

<img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.6/CustomCollider.gif" width=50% height=50%>

## Decals Support

The engine now supports decals.

<img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.6/decal.gif" width=50% height=50%>

<img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.6/Decals_Example.gif" width=50% height=50%>

download the example [here](https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.6/examples/Range_Decals_Example.range).

## Halo Material Support

Halo offers another method of rendering as if vertices were points.

<img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.6/HaloSupport.gif" width=50% height=50%>

<img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.6/HaloOption.png" width=50% height=50%>

## Python 3.11

Python has been updated to version 3.11, bringing new features and performance improvements.

<img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.6/Python.png" width=50% height=50%>

## New components interface

New look of components has been implemented with support for submenus.

<img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.6/ComponentsInterface.png" width=50% height=50%>

```py
from Range import *
from collections import OrderedDict

class Component(types.KX_PythonComponent):
    # Put your arguments here of the format ("key", default_value).
    # These values are exposed to the UI.
    args = OrderedDict({
    "C_Icons"                           : "PROP_ON",
    
    "C_Header/Header Name Here/BLENDER" : True,
    "SomeBool" : False,
    "SomeInt" : 0
    
    })
    
    def awake(self, args):
        ...

    def start(self, args):
        ...
        
    def update(self):
        ...
```

## AABB python

Now it is possible to obtain the volume of objects.

<img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.6/AABB.gif" width=50% height=50%>

```py
KX_BoundBox.volume
```

## Input System
New key mapping system has been added to this version. More flexible and with more options than the old system (logic.keyboard ...).

This system is located in the userpreferences -> Input System tab.

It works with three tables;
- Input Maps: Table containing key combinations for each condition.
- Input Table: Table containing all key calls.
- Input Binding: Input binding is actually the key that will be pressed or the use of information such as joysticks, mouse position, etc.

Also has some features for binding such as processors. Processors allow you to directly change the result of the value.

The Input System is a great resource, if you want to learn more about how to use this tool, start with a [Video Tutorial Soon](https://www.youtube.com/@rangeengine/videos).

<img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.6/InputSystem.png" width=50% height=50%>

## Sound Effects

A feature highly requested by the community, Range now supports sound effects, so far it only has reverberation but new effects will be added in the future.

check the example video [here](https://www.youtube.com/watch?v=BlxwGHnvy9Q) or click on the image bellow.
<div align="left">
      <a href="https://www.youtube.com/watch?v=BlxwGHnvy9Q">
         <img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.6/Soundeffects.png" width=50% height=50%>
      </a>
</div>

At moment only Speaker supports sound effects, it does not work using only the AUD library.

```py
KX_Speaker.SetEffect(type=aud.AUDIO_EFFECT_REVERB, filter=aud.AUDIO_FILTER_INVALID) # Set Effect and Filter
KX_Speaker.GetActiveEffect() # Get Active Sound Effect
KX_Speaker.GetActiveEffectFilter() # Active Filter Effect

KX_Speaker.RemoveEffect() # Removes active effect.

# Parameters

KX_Speaker.reverb_density
KX_Speaker.reverb_diffusion
KX_Speaker.reverb_gain
KX_Speaker.reverb_decay_time
KX_Speaker.reverb_decay_hf_ratio
KX_Speaker.reverb_reflections_gain
KX_Speaker.reverb_reflections_delay
KX_Speaker.reverb_late_reverb_gain
KX_Speaker.reverb_late_reverb_delay
KX_Speaker.reverb_air_absorption_gain_hf
KX_Speaker.reverb_room_rolloff_factor
KX_Speaker.reverb_decay_limit_hf

KX_Speaker.filter_gain
KX_Speaker.filter_gainlf
KX_Speaker.filter_gainhf
```

See full documentation [here](https://rangeengine.tech/api/16/html/index.html)

There is also an example to [download](https://rangeengine.tech/store/products/id=010) on the website to implement the Sound Effect in your games quickly and practically.

Start with a [Video Tutorial Soon](https://www.youtube.com/@rangeengine/videos).

## Real-Time Mesh Creation

It is now possible to create meshes in real time with KX_MeshBuilder. We are used this feature to make a MineClone as an example. But that doesn't apply to just that, do whatever you imagine.

<img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.6/realtimeMeshCreation_Mineclone.png" width=50% height=50%>

download the example [here](https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.6/examples/MeshBuilder_Example.range).
This example contains the basics of creating a quad with meshbuilder and applying texture.

See full documentation [here](https://rangeengine.tech/api/16/html/api/Range.types.KX_MeshBuilder.html#KX_MeshBuilder).

Start with a [Video Tutorial Soon](https://www.youtube.com/@rangeengine/videos).

## New Particle System
Previously, to create particles it was necessary to create the system from scratch, now EasyEmit has been implemented in Range, completely rewritten and optimized, bug fixes and much more.

<img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.6/NewEasyEmit.gif" width=50% height=50%>

<img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.6/ParticleSystem.gif" width=50% height=50%>

## setActionLayerSpeed
Now possible to change the animation speed more precisely.

<img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.6/SetActionLayerSpeed.gif" width=75% height=75%>

```py
KX_GameObject.setActionLayerSpeed(Layer, Speed)
```

## Text Object Update
The use of text object is still important in range 1.5 for making GUI, so it received a cleanup and some improvements,
Now bfont has been completely replaced for roboto-medium, there is no reference to bfont and bfont-mono in the source code.

Added partial support for text alignment.

<img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.6/TextParagraph.gif" width=50% height=50%>

It is now possible to add shadows to your texts, can change color and position.

<img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.6/TextShadows.gif" width=50% height=50%>
<img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.6/TextShadows_loc.png" width=50% height=50%>

## Logic Bricks Update
Some improvements have been added, it is now possible to add color to bricks.

<img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.6/GE_LogicUpdate.gif" width=25% height=25%>

And if you want to write down what each action does, you can now write it down on the sensor!

<img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.6/GE_LogicUpdate_Notes.png" width=25% height=25%>

## Sun Shadow Fade Out
Shadow fade out has been implemented on the sun lamps, with this it is possible to make a fade between the end of the shadowmap, removing the ugly clip.

<img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.6/SunShadowFade.gif" width=50% height=50%>

## Invisible Object with LOD
LOD is essential for games, now it is possible to make the object invisible depending on the distance, this can save a lot of performance.

<img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.6/Lodi.gif" width=50% height=50%>

<img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.6/Lodi_loc.png" width=25% height=25%>

## setCustomMouse
New python function to be able to change the mouse icon in game mode. In additional a new optional option to disable mipmap, so you can use pixelated cursors!

<img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.6/CustomMouse.gif" width=25% height=25%>

If you want to know how you can use this feature, download the example [here](https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.6/examples/CustomMouseCursor_Example.zip)

<img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.6/CustomMouse_Example.gif" width=75% height=75%>

```py
render.setCustomMouse(filepath, useMipMap)
```

## getProcessorName
Returns the processor name and GHz.

<img src="https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.6/getProcessorName.png" width=50% height=25%>

```py
logic.getProcessorName()
```

## Shaders changes
- Change blend mode to screen mode (see [3902956](https://github.com/rangeengine/Range-Engine/commit/3902956))
- Range: Additive Mist (see [b67f439](https://github.com/rangeengine/Range-Engine/commit/b67f439))

## Bug Fixes
- Fix Speaker SetSound (see [26d8174](https://github.com/rangeengine/Range-Engine/commit/26d8174))
- Fix Crash when using fullscreen mode in standalone (see [ee3c888](https://github.com/rangeengine/Range-Engine/commit/ee3c888))
- Fix Libload: Fix libload occluders (see [cf6bfbd](https://github.com/rangeengine/Range-Engine/commit/cf6bfbd))
- Fix GHOST: Some fixes for fullscreen and windowed mode (Win32) (see [6bb0a9c](https://github.com/rangeengine/Range-Engine/commit/6bb0a9c))
- Fix Text: Fix excessive use of RAM memory (see [3f8c3a7](https://github.com/rangeengine/Range-Engine/commit/3f8c3a7))
- Fix missing texture color space options in Linux (see [1af2a39](https://github.com/rangeengine/Range-Engine/commit/1af2a39))
- Fix Fix UI popup refresh (see [5f461da](https://github.com/rangeengine/Range-Engine/commit/5f461da))
- Fix Animation Events: Fix replication problem (see [d0ded6e](https://github.com/rangeengine/Range-Engine/commit/d0ded6e))
- Fix bug invisible objects (see [8612465](https://github.com/rangeengine/Range-Engine/commit/8612465))
- Fix Speakers: Fix start init (see [64379f8](https://github.com/rangeengine/Range-Engine/commit/64379f8))
- Fix GHOST Armature In Game (see [56dafe8](https://github.com/rangeengine/Range-Engine/commit/56dafe8))
- Fix EventToString() in mouse.inputs (see [5084848](https://github.com/rangeengine/Range-Engine/commit/5084848))
- Fix crash when trying to use lamp data with shadows activated (see [76332f4](https://github.com/rangeengine/Range-Engine/commit/76332f4))
- Fix Texture Mapping Not Update (see [a4fd5bf](https://github.com/rangeengine/Range-Engine/commit/a4fd5bf))