![](https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.4/range14splash.png?raw=true)

# Changes in Range Game Engine 1.4

## Two Sided Shadows

It is able to generate correct shadows on both sides of the object.

![CastTwoSided](https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.4/twosidedshadows.gif?raw=true)

This technique is especially useful for vegetation, ensuring that shadows are consistent and realistic in all situations. This contributes to the immersion and overall visual quality of the game.

## Matching feature highlighted

![MatchStatement_range_example](https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.4/matchingfeature.gif?raw=true)

Currently, while there are still no specific updates focusing on the engine internal text editor, we continue to perform necessary maintenance. With the new features of Python, such as the match statement, keywords related to this feature are now highlighted in the editor, such as "match" and "case".

## Windows: Dark Mode Title Bar

![TitleBarColor](https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.4/darkmode.gif?raw=true)

In Windows systems now has support for dark mode in window.

## Shading/PBR Updates
New graphical improvements that improve the quality of games made on Range Engine!

![12to14_Comparison](https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.4/pbrshadingupdates.gif?raw=true)

* Added support for 'Tangent Shading' option to make anisotropy possible.
* Wardison shader model uses roughness value.
* Phong and CookTorr shaders uses roughness input.
* Energy conservation now uses pixel variant result instead of uniform shader inputs.
* Equirectangular World texture ugly seam got fixed by using 'texture2DLod' glsl function.
* Each light now contributes with a Ambient component calculated through their attenuation factor.
* Subsurface scattering shader was completely refactored
* to account for low and high scale light scattering.
* energy conservation rework.
* Added simple ggx model for when shaders are off.
* Lambert Custom diffuse shader model now uses "translucency" to determine the light diffuse reflectivity.

### PBR (Physically Based Rendering)
Range Engine 1.4 brings new PBR shading to improve texture quality The goal is to produce realistic images that are consistent with the laws of physics, including the behavior of light on different surfaces and lighting conditions.

![image](https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.4/pbr.png?raw=true)


## Alpha Multiply

![image](https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.4/alphamultiply.png?raw=true)

Alpha multiply create a smooth blend between two objects using their transparency (alpha) values unlike "Add" which adds the color values of the two objects, resulting in a brighter image.

![image](https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.4/alphamultiplyoption.png?raw=true)

It can be useful in cases like special effects, adding is sometimes a rough blending method and may not give the desired result...

## Animation Events

![image](https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.4/animationevents.png?raw=true)

One of the great features of this new version is animation events, it is a fundamental feature to create animations with complex effects and behaviors.

Also available on logic bricks!

![image](https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.4/animationeventslogicbrick.png?raw=true)

## New ChangeColor Actuator
Able to change the object color of the object, useful for making effects.

![image](https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.4/changecolorlogicbrick.png?raw=true)

## New Debug Mode

![image](https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.4/debugmode.png?raw=true)

With the new **debug mode** it is possible to debug your game more easily in real time, there are several interesting features and functionalities in it! Debug Mode continued to receive improvements over time.

![image](https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.4/debugmoderealtimeobjecttransform.png?raw=true)

## Animation Culling
Community request, Animation Culling offers the option to disable/enable the culling exercised on the armor, sometimes you will have problems with this if you want to make cutscenes in real time for example.

![image](https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.4/animationculling.png?raw=true)

## SSS (Subsurface Scattering) ReWorked

Brings improvements in simulation accuracy, allowing you to obtain more realistic and attractive results. SSS ReWorked offers faster and more accurate subsurface rendering, which means your translucent materials will look more natural and smooth.

![image](https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.4/subsurfacescattering.png?raw=true)

## Physics LOD Update

The Physics LOD Update option causes the level of detail (LOD) of objects in the scene to update not only the mesh, but also the physical mesh. Use when needed as it has a high performance impact.

![PhysicsLOD](https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.4/physicslod.gif?raw=true)

## Viewport Icons Support

One of the cool things that changes the face of the gameengine in the preview is the support for icons in the viewport!

![view3d](https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.4/viewporticons.gif?raw=true)

**Can be customized by the user**, the images are in **2.79 > datafiles > view3d_icons**.

![image_copiar](https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.4/viewporticonsfull.png?raw=true)

## Interface Changes

**UI Interface** received several improvements and fixes.

Thanks to the [LATE](https://codeberg.org/Flicker_i386/Legacy_Animation_Tool_Extended/commits/branch/LATE_0.1.X?page=5) project we managed to speed up the interface development process.

![UserSettings_Range](https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.4/interfaceupdates.gif?raw=true)

various other interface changes, as well as the initial decorator implementation

![GIF 03-05-2023 23-01-33](https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.4/propertiesinterfaceupdates.gif?raw=true)

## Range Protected File
Range Engine now has a new layer of protection for files called ".rasec". This is a Range Engine exclusive file extension that offers an additional layer of security for you games, use in conjunction with Range Armor which already has support for this file type!

![image](https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.4/rangeprotectedfile.png?raw=true)

## New big update on Range Armor
**Range Armor** has been improved with new changes across the board, it should now work in conjunction with range engine rasec files. Now exported games in the new version can offer a great improvement in the speed of initializing the games, better security and in addition to fix several bugs in the files.

![image](https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.4/rangearmor.png?raw=true)

# First Official Tools

## RanGE: Object Pencil
with the object pencil it is even easier to add various objects on the terrain.

![ObjectPencil](https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.4/objectpencil.gif?raw=true)

Just select the object, then click on **PickObjects**, select the terrain and click on **DrawClones**, start adding!

## RanGE: Components Label
Components Label brings the facility to register/create components. no longer need to suffer to add a component to the object.

![Add](https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.4/componentslabel.gif?raw=true)

Add your scripts in the folder called "scripts", you can also create subfolders to organize your project.

### small additions

**- added bge.render.getGraphicsCardRenderer()**
functionality requested by the Chaosfuchs supporter, This returns the graphics card name.

**- added Copy Components To Selected**
Feature requested since legacy version, but never added...

![Screenshot_5](https://github.com/rangeengine/Range-Engine-Wiki/blob/main/releasenotes/1.4/copycomponentstoselected.png?raw=true)

**- Remove SlowParent from editor**
This is something that haunts many Devs, SlowParent in the editor. It moves the objects unwanted.
Only removed from the editor, GameEngine code will remain.

## Misc changes
- KX_Speaker initial support (see [b9edd6a](https://github.com/rangeengine/Range-Engine/commit/b9edd6a))
- Change the loading window background color (see [39d90ea](https://github.com/rangeengine/Range-Engine/commit/39d90ea))
- UI: TAB Backend (see [b3c266f](https://github.com/rangeengine/Range-Engine/commit/b3c266f))
- UI: Initial popover support for panels (see [c5907db](https://github.com/rangeengine/Range-Engine/commit/c5907db))
- Shading: Rewrite Mapping node with dynamic inputs (see [f0e17ff](https://github.com/rangeengine/Range-Engine/commit/f0e17ff))
- alignAxisToVect() is deprecated, now use LookAt() (see [8a3103d](https://github.com/rangeengine/Range-Engine/commit/8a3103d))

## Bug Fixes
- Animation: Fix deformable objects culling (see [1827ca4](https://github.com/rangeengine/Range-Engine/commit/1827ca4))
- Fix bpy undefined symbol (see [997adbe](https://github.com/rangeengine/Range-Engine/commit/997adbe))
- Fix missing keys with certain keyboard layouts (see [7016501](https://github.com/rangeengine/Range-Engine/commit/7016501))
- Fix material tab is gone (see [b6f8641](https://github.com/rangeengine/Range-Engine/commit/b6f8641))
- Fix missing keys with certain keyboard layouts (see [7016501](https://github.com/rangeengine/Range-Engine/commit/7016501))
- Fix KeyToCharMap Table (see [3c21310](https://github.com/rangeengine/Range-Engine/commit/3c21310))
- Fix missing keys with certain keyboard layouts (see [7016501](https://github.com/rangeengine/Range-Engine/commit/7016501))
- Fix NC_LOGIC notification to "new" NC_GAME tab (see [b1ca3c8](https://github.com/rangeengine/Range-Engine/commit/b1ca3c8))
- Fix Add Torus (see [0e5f95c](https://github.com/rangeengine/Range-Engine/commit/0e5f95c))
- Fix NC_LOGIC notification to "new" NC_GAME tab (see [b1ca3c8](https://github.com/rangeengine/Range-Engine/commit/b1ca3c8))
- Fix wrong crt for libjpeg and pthreads (see [77d603e](https://github.com/rangeengine/Range-Engine/commit/77d603e))
- Fix const char *stype (see [05c2bbb](https://github.com/rangeengine/Range-Engine/commit/05c2bbb))