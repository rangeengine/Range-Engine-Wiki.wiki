[[https://cdn.discordapp.com/attachments/745764475080147044/1033944085129592862/unknown.png|alt=]]

# Changes in Range Game Engine 1.2

## Python 3.10
RanGE 1.2 has the latest stable version of python with all new features and improvements. **Added Postponed annotations support.**
![](https://cdn.discordapp.com/attachments/745764475080147044/1033944853450596423/unknown.png)

## GameEngine DeltaTime
You can now apply framerate independence.  **We recommend starting using this in your games from now on.**
```diff
- Warning: DeltaTime was also applied to logic bricks in motionActuator. this will change your speed to the time scale. 
- So it's normal when migrating your project the character to be very slow.
```

![](https://cdn.discordapp.com/attachments/745764475080147044/1033950508534206554/DeltaTimeV3.gif)

## Enable/Disable Python Component Execution in interface
**Extremely useful for debug your game.**

![](https://cdn.discordapp.com/attachments/745764475080147044/1033951502500368414/PythonComponentExecButton.gif)

## Range Armor
Finally a new exporter integrated into the engine.
You can export your game to several different platforms at once (Windows64, Windows32 and Linux).

_RangeArmor is a fork to the BGArmor project._
![](https://cdn.discordapp.com/attachments/745764475080147044/1033952133076226048/RangeArmor.gif)

## New MouseLook Method
Now there is a new method to create a mouselook, using mouseDelta, one of the most current ways to make a mouselook. only 3 lines are needed to create!

![](https://cdn.discordapp.com/attachments/745764475080147044/1033956740556922950/NewMouseLook.gif)

_Without the famous sliding bug when creating a mouseLook or something like that._

## SetPosition in motionActuator
Useful for placing objects or the character in specific places
![](https://cdn.discordapp.com/attachments/1000581051191668787/1032093526588149810/GIF_18-10-2022_21-48-35.gif)

_Teleport example_

![](https://cdn.discordapp.com/attachments/481036814539292674/1032117759909318656/GIF_18-10-2022_23-24-31.gif)

## Bug Fixes
- Fix critical crash on startup. (see [1b2a9af](https://github.com/rangeengine/Range-Engine/commit/1b2a9af))
- Fix invalid exception used in 'rna_xml'. (see [a12124e](https://github.com/rangeengine/Range-Engine/commit/a12124e))
- Fix T86765: Custom properties are included in __dir__ (see [93d78df](https://github.com/rangeengine/Range-Engine/commit/93d78df))
- Fix memory leak in IDPropertyGroup.pop() (see [93d78df](https://github.com/rangeengine/Range-Engine/commit/93d78df))


## Misc changes
- Remove CM_Warning() no sound datablock. (see [6764df5](https://github.com/rangeengine/Range-Engine/commit/6764df5))
- Resources: Remove small splash screen image variant. (see [965727e](https://github.com/rangeengine/Range-Engine/commit/965727e))
- Remove string version in Window Title. (see [b99e089](https://github.com/rangeengine/Range-Engine/commit/b99e089))
- Add new parameters to layout.separator(). (see [6764df5](https://github.com/rangeengine/Range-Engine/commit/6764df5))
- UI: support drawing panels from multiple contexts. (see [f958f30](https://github.com/rangeengine/Range-Engine/commit/f958f30))
- Cleanup/Windows: Separate out the MS-CRT into a subfolder. (see [e6142b3](https://github.com/rangeengine/Range-Engine/commit/e6142b3))
- Move engine type to properties_render (see [39409a4](https://github.com/rangeengine/Range-Engine/commit/39409a4))