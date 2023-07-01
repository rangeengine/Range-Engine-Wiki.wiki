[[https://cdn.discordapp.com/attachments/745764475080147044/1124291506556117034/image.png|alt=]]

# Changes in Range Game Engine 1.4

## Shading/PBR Updates
New graphical improvements that increase the quality of games made on the range engine!

![12to14_Comparison](https://github.com/rangeengine/Range-Engine-Wiki/assets/35436445/9dad5fc7-347d-4854-bd9a-f9794c359ceb)

* Added support for 'Tangent Shading' opition to make anisotropy possible.
* WardIso shader model uses roughness value.
* Phong and CookTorr shaders uses roughness input.
* Energy conservation now uses pixel variant result instead of uniform shader inputs.
* Equirectangular World texture ugly seam got fixed by using 'texture2DLod' glsl function.
* Each light now contributes with a Ambient component calculated through their attenuation factor.
* Subsurface scattering shader was completely refactored
* to account for low and high scale light scattering.
* and energy conservation.
* Added simple ggx model for when shaders are off.
* Lambert Custom diffuse shader model now uses "translucency" to determine the light diffuse reflectivity.

### PBR (Physically Based Rendering)
Range Engine 1.4 brings new PBR shading to improve texture quality The goal is to produce realistic images that are consistent with the laws of physics, including the behavior of light on different surfaces and lighting conditions.

![image](https://github.com/rangeengine/Range-Engine-Wiki/assets/35436445/01aa0ff8-86b2-4d7a-9f0e-44e3668bcfe9)


## Alpha Multiply

![image](https://github.com/rangeengine/Range-Engine-Wiki/assets/35436445/f9a10e32-0ab6-4812-a77f-faf6704a6d4a)

Alpha multiply create a smooth blend between two objects using their transparency (alpha) values unlike "Add" which adds the color values of the two objects, resulting in a brighter image.

![image](https://github.com/rangeengine/Range-Engine-Wiki/assets/35436445/84777e11-8548-407a-aa01-5be4c03e4fd0)

It can be useful in cases like special effects, adding is sometimes a rough blending method and may not give the desired result...

## Animation Events

![image](https://github.com/rangeengine/Range-Engine-Wiki/assets/35436445/e431236e-7f14-4133-a4df-c3260b61cda9)

One of the great features of this new version is animation events, it is a fundamental feature to create animations with complex effects and behaviors.

Also available on logic bricks!

![image](https://github.com/rangeengine/Range-Engine-Wiki/assets/35436445/6ee15596-ea5b-4e6b-bf2d-968292a3468e)

## New ChangeColor Actuator
Able to change the object color of the object, useful for making effects.

![image](https://github.com/rangeengine/Range-Engine-Wiki/assets/35436445/2e06733a-437a-4fdd-9c40-a8c07f73f441)

## New Debug Mode

![image](https://github.com/rangeengine/Range-Engine-Wiki/assets/35436445/f1be0c53-863f-4e21-9f75-5117343b9f40)
With the new debug mode it is possible to debug your game more easily in real time, there are several interesting features and functionalities in it! Debug Mode continued to receive improvements over time.

![image](https://github.com/rangeengine/Range-Engine-Wiki/assets/35436445/79c07f9c-4fb2-4074-b31f-da4d47dc1a0d)

## Animation Culling
Community request, Animation Culling offers the option to disable/enable the culling exercised on the armor, sometimes you will have problems with this if you want to make cutscenes in real time for example.

![image](https://github.com/rangeengine/Range-Engine-Wiki/assets/35436445/b7fa8144-2684-4132-9e2e-c299d2d8783c)

## SSS (Subsurface Scattering) ReWorked

Brings improvements in simulation accuracy, allowing you to obtain more realistic and attractive results. SSS ReWorked offers faster and more accurate subsurface rendering, which means your translucent materials will look more natural and smooth.

![image](https://github.com/rangeengine/Range-Engine-Wiki/assets/35436445/e87506b3-6cb4-4561-b374-96ca8d27b0b4)

## Physics LOD Update

The Physics LOD Update option causes the level of detail (LOD) of objects in the scene to update not only the mesh, but also the physical mesh. Use when needed as it has a high performance impact.

![PhysicsLOD](https://github.com/rangeengine/Range-Engine-Wiki/assets/35436445/6a3f427b-a0a2-41f8-bbeb-4e06229860f8)

## Range Protected File
Range Engine now has a new layer of protection for files called ".rasec". This is a Range Engine exclusive file extension that offers an additional layer of security for you games, use in conjunction with Range Armor which already has support for this file type!

![image](https://github.com/rangeengine/Range-Engine-Wiki/assets/35436445/01da0bff-537f-46e2-84c5-853751c5a468)

## New big update on Range Armor
Range Armor has been improved with new changes across the board, it should now work in conjunction with range engine rasec files. Now exported games in the new version can offer a great improvement in the speed of initializing the games, better security and in addition to fix several bugs in the files.

![image](https://github.com/rangeengine/Range-Engine-Wiki/assets/35436445/3b2d46c9-a83d-46db-ba50-ca8f5e2f9976)

## Misc changes
- KX_Speaker initial support (see [b9edd6a](https://github.com/rangeengine/Range-Engine/commit/b9edd6a))
- Change the loading window background color (see [39d90ea](https://github.com/rangeengine/Range-Engine/commit/39d90ea))
- UI: TAB Backend (see [b3c266f](https://github.com/rangeengine/Range-Engine/commit/b3c266f))
- UI: Initial popover support for panels (see [c5907db](https://github.com/rangeengine/Range-Engine/commit/c5907db))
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