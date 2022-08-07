Temporary image
[[https://github.com/UPBGE/Images/blob/master/0.2.5/release_b.png|alt=]]

# Changes in first release 1.0
Version based on upbge 0.2.5b

## Text Resolution
![Text Resolution](https://cdn.discordapp.com/attachments/603708454158336010/774332213700591637/TextReso.gif)

No need to change text resolution by script anymore, for example:
```python
# KX_FontObject
own = bge.logic.getCurrentController()
own.resolution = 5
```
```diff
- Warning: High resolution can use a lot of memory and may crash.
```

## Icons in python components
Image Here! []

Adding icons to components is very simple, at the beginning of args in components add the key "C_Icons" and the value put the name of the icon you want to insert (like: "C_Icons" : "BLENDER").

### Example 01
```python
args = OrderedDict({
"C_Icons" : "BLENDER+QUESTION"
})
```

### Example 02
To do!

## Repeat For in delay sensor
![](https://cdn.discordapp.com/attachments/1000581051191668787/1005971961278636152/repeatFor.png)

Number of times the sensor will repeat before stopping.

## New Game Profiler Visual
Image Here! []

now with a new look for better viewing

## Bugs fixed
- Fix Character Physics sliding. (see [98efecd4b9fb297d3fbca9e8dd283eb864a08c09](https://github.com/EndSSgamesStudio/Range-Engine/commit/98efecd4b9fb297d3fbca9e8dd283eb864a08c09))
- Fix Crash when trying to create a texture in texture node. (see [3ad4e7a317f249dff2231b68e7e4216bff36cbda](https://github.com/EndSSgamesStudio/Range-Engine/commit/3ad4e7a317f249dff2231b68e7e4216bff36cbda))
- Fix python components does not respect logic flag. (see [50d5d25b9cfe043c2b216ccdf3ddaf42a76c3cd2](https://github.com/EndSSgamesStudio/Range-Engine/commit/50d5d25b9cfe043c2b216ccdf3ddaf42a76c3cd2))