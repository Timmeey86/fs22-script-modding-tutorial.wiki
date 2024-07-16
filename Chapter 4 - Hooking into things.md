# Requirements

This chapter assumes you've completed chapters 1-3.

# Overview

These are the currently known ways of triggering code in your mod, some of which were already covered in chapter 2:

- Executing code before or after a base game method
- Overwriting/Replacing a base game method
- Event listener classes
- Specializations

At the end of the chapter we will create a mod which showcases all of these options.

# Appending, prepending and overwriting


## Basic syntax
These were already covered in chapter 2, so here's a quick reminder:

```lua
Player.update = Utils.prependedFunction(Player.update, function(player)
    print("This is called before Player.update")
end)
Player.update = Utils.appendedFunction(Player.update, function(player)
    print("This is called after Player.update")
end)
Vehicle.udpate = Utils.overwrittenFunction(Vehicle.update, function(vehicle, superFunc, dt)
    print("This is called before Vehicle.update")
    superFunc(vehicle, dt)
    print("This is called after Vehicle.update")
end)
```

Once again, if you use `overwrittenFunction`, make sure you call `superFunc` preferrably in every code path since otherwise:
- Changes made by GIANTS in the original method will not affect users of your mod, causing all kinds of side effects
- Other mods which are loaded before your mod and override the same method might get completely broken or even cause your mod to fail
- Even without other mods or changes by GIANTS you might face issues because a part of the original game code never gets executed

## Notes on `superFunc`
There are some more things to consider for `overwrittenFunction`: 

When overriding
```lua
Vehicle:update(dt)
```
the syntax of a function which could override that would be
```lua
function MyMod:onUpdateVehicle(superFunc, dt)
```

This makes many people believe that `superFunc` would is always the first argument.

However, since `function A:b()` is just syntactic sugar for `function A.b(self)`, the arguments are actually
```lua
function MyMod.onUpdateVehicle(self, superFunc, dt)
```

So `superFunc` is in fact always the *second* argument. GIANTS probably made it that way so `superFunc` does not interfere with the `:` syntax.
However, it is advised to use the long form and call the first argument differently like so:
```lua
function MyMod.onUpdateVehicle(vehicle, superFunc, dt)
   -- some code
   superFunc(vehicle, dt)
   -- some other code
end
```

As mentioned in chapter 2, the reason for this is that the first example could mislead you into thinking `self` would be an instance of `MyMod` rather than `Vehicle` when bugfixing the code a year after release.

## Overriding non-class functions

Whether intended or not, it's also possible to override "static" functions, i.e. functions which are not part of a GIANTS class.
Since `superFunc` is *always* the second argument, this means a function like
```lua
function DebugUtil.drawDebugNode(node, text, alignToGround, offsetY)
```
would be overridden as
```lua
function MyMod.drawDebugNode(node, superFunc, text, alignToGround, offsetY)
```

# Event listeners

In addition to appending/prepending/overriding functions, it's also possible listen to certain in-game events. This can be used for initialization and cleanup, for example, but also for key and mouse events, if you'd ever need that.

The way event hooks work in FS is you simply define any class, create an instance of it and register it:

```lua
-- Define a class 
MyMod = {}
local MyMod_mt = Class(MyMod)
function MyMod.new()
    local self = setmetatable({}, MyMod_mt)
    return self
end

-- Create an instance
local myMod = MyMod.new()

-- Add the instance as event listener on load, and remove it when the player exits to the main menu
FSBaseMission.load = Utils.prependedFunction(Mission00.load, function() addModEventListener(myMod) end)
FSBaseMission.delete = Utils.appendedFucntion(FSBaseMission.delete, function() removeModEventListener(myMod) end)
```

The reason for handling both `add` and `remove` is that your mod would otherwise keep doing things after the player returned to the main menu and loaded a different save without your mod active, or when loading a save game twice, there could be two instances of your mod running.

You can listen to actual events by adding functions with predefined names to your class. All functions are optional: Only the ones which are defined will be called. There will be no error if a function is not defined.

The currently known functions are:

```lua
function MyMod:loadMap(filename)
-- This gets called at some point during the loading screen, when the map itself has finished loading. There might still be further initialization or network synchronization going on after this
end

function MyMod:deleteMap()
-- This gets called when the player returns to the main menu.
-- If your mod has some kind of global state, this could be used to reset/remove that state
end

function MyMod:update(dt)
-- This gets called very often. If your mod causes heavy fps drops, your code which is hooked to this method is potentially the cause.
-- dt is the delta-time since the last update. Useful for anything related to physics or animation.
end

function MyMod:draw()
-- This gets called on every frame. You should do even less calculations than in update(), here
end

function MyMod:mouseEvent(posX, posY, isDown, isUp, button)
-- Reacts to every single mouse event, including mouse move events.
-- Very few mods will need this, it is usually better to make use of input actions (yet another future tutorial chapter) instead.
-- If you override it, keep calculations to a minimum. Imagine 20 mods calculating stuff every time you move the mouse...
end

function MyMod:keyEvent(unicode, sym, modifier, isDown)
-- Similar to mouseEvent(), this is for key presses/releases
end
```

# Specializations

# An example mod which combines different types of hooks

# Notable methods to hook into