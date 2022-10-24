[[https://cdn.discordapp.com/attachments/745764475080147044/1033944085129592862/unknown.png|alt=]]

# Changes in Range Game Engine 1.2

## Python 3.10
RanGE 1.2 has the latest stable version of python with all new features and improvements.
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
## Bugs fixed
ToDo!

## Misc changes
ToDo!