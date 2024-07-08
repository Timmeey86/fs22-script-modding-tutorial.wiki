This chapter will teach you:
- Different ways of finding what you are looking for
- Different ways of displaying information to verify you found the right thing

We'll apply the same scenario to different ways of finding and displaying information so you can pick the best approach for any situation.

For this chapter, we can continue using the FS22_MyFirstMod folder we created in the previous chapter.

# The scenario

Imagine we want to acquire the name of the vehicle the player is sitting in, so we can display it in some kind of UI

# Finding things in the LUADOC

The first source of information is the search function on GDN: https://gdn.giants-software.com/search.php (don't need to be logged in to use it).

Unfortunately, searching vor vehicle.name or similar won't lead to success. Instead, we need to find the class. Let's try "Vehicle":
![Vehicle Search Results](c2_res/VehicleSearchResults.png)

You'll get a long list of results. Scroll down a bit and see if you can find a class which is just called "Vehicle":

![Search result of vehicle class](c2_res/VehicleSearchResult.png)

Click the link there to get to the documentation page of the Vehicle Class.

So the LUADOC will just contain a list of properties, right?
No, it does not, because in lua, you don't *really* have classes and every class is basically a table of dynamic properties behind the scenes. This makes auto-documenting properties quite a bit challenging.

The options you have are:
- Check the list of functions and see if it contains what you want to know
- Check if the class has a `load` function, which initializes *most* properties most of the time.

In this case, there's three things which could be interesting:
- The [getName](https://gdn.giants-software.com/documentation_scripting_fs22.php?version=script&category=61&class=644#getName9580) function which seems to draw the name somewhere out of the store .
- The [getFullName](https://gdn.giants-software.com/documentation_scripting_fs22.php?version=script&category=61&class=644#getFullName9558) function which prepends the brand name by the looks of it
- The [load](https://gdn.giants-software.com/documentation_scripting_fs22.php?version=script&category=61&class=644#load9615) function which initializes `self.configFileNameClean`, `self.typeName` and `self.customEnvironment`, which contains the name of the mod

Ok, but which option is it? We could print them to figure that out, but how do we get the vehicle instance?

Let's explore this in the debugger of GIANTS Studio.

# Analyzing the properties in the debugger

## Pausing the game at the right kind of moment

If you haven't done the [setting up part](Chapter%201%20-%20Setting%20up) yet, now would be a good idea to do so. The tutorial will assume you did.

Unless it's still open, start GIANTS Studio now and open your FS22_MyFirstMod project (it will automatically open whatever had been opened when exiting).

If you still have a breakpoint set in the lua file, remove it now.

Select the `save20` configuration in GIANTS Studio next to the green arrow, then click the arrow or press F5. If configured correctly in the previous chapter, this should start the game while skipping the intro videos and directly load you into save game #20.

Once you are loaded into the game, jump into any vehicle, switch to GIANTS Studio and press the pause button:

![Pause button](c2_res/PauseButton.png)

## Getting to know the Globals tab

In the bottom-left area of the screen, switch to the "Globals" tab unless it's already active. In order to find information about vehicles, you could type "vehicle" into the search bar, but that would filter the list to show only things which contain "vehicle" *without displaying all of their children*. That means you'd find the vehicle class, but nothing related to names.

Instead, scroll down almost all the way to the bottom and unfold the "Vehicle" entry:

![Unfolded vehicle entry in globals tab](c2_res/Globals_VehicleUnfolded.png)

Ok, great, but why don't we see any of the things we found in the LUADOC?

Well, two reasons:
1. This is only static information about the Vehicle class. If you want to see properties, you need an instance first.
2. Functions are hidden by default. You could open the "Filter" dropdown next to the search bar and activate functions, but all it would tell you is that the function exists. This can be helpful in some cases, but in this one, we already know from the LUADOC.

## Finding the instance of the current vehicle

By GIANTS convention, every instance of an object which may need to be accessed by another script is stored directly or as a child of a global variable with the prefix `g_`.

The probably most important object of them all is `g_currentMission`.

Let's find it in the list of globals and unfold it. If you scroll down a bit after doing so, there's an interesting section here:

![Controlled Vehicle and Vehicle Name](c2_res/ControlledVehicleAndVehicleName.png)

"controlledVehicle" sounds like just the thing we're looking for. Additionally, there's a `currentVehicleName` property which looks even more so. We could stop right here and continue with our lucky find, but for the sake of learning how to use the debugger, let's continue by unfolding "controlledVehicle".

Let's then take a look at the properties we found in the LUADOC:

- `configFileNameClean`: In my case, that's "pickup1986". Helpful, but not quite there.
- `typeName`: "car". Might be useful in some situations.
- `customEnvironment`: This is not in the list. Which probably means it is `nil` and will only contain the mod name if it's from an actual mod rather than base game.

That's not satisfying yet. What's missing are the `getName` and `getFullName` functions.

## Executing methods in the debugger

From the Globals tab, we know that `g_currentMission.controlledVehicle` is the object we're interested in. So how do we execute any of the object's methods? Do we need to quit the game and add some calls to the script?

There's a faster way in this case:

Switch to the "Script Console" tab in the same window where the "Globals" tab is.

Let's try printing the `typeName` first, to figure out how the script console works.

In the bottom half of the Script Console, enter the following code:

```lua
print(g_currentMission.controlledVehicle.typeName)
```

Execute the code with [Ctrl]+[Enter], and look in the "Output" tab of the window in the bottom-right. You should see something like "car", "tractor" or similar, dependent on what you're sitting in.

You'll also realize that the bottom half of the script console is empty. If you needed to modify the script, you could copy it from the top half again, but if you ever close GIANTS Studio, it's gone. It's therefore recommended to get a habit of writing your script somewhere else, maybe in Notepad++ or VSCode, and store it in a file, and only then [Ctrl]+[V] and [Ctrl]+[Enter] in the script console.

Luckily, you can copy the scripts from this tutorial for now. Let's try printing the result of the two functions we're interested in:

```lua
print(g_currentMission.controlledVehicle:getName())
print(g_currentMission.controlledVehicle:getFullName())
```

In my case, this outputs
```txt
Pickup 1986
Lizard Pickup 1986
```

Before we conclude the Script Console, let's take a moment to talk about a very important aspect of lua syntax. If you're not experienced with lua, you might think that `object:method()` is the way to call a method in lua. However, the code above could have been written like this:

```lua
print(g_currentMission.controlledVehicle.getName(g_currentMission.controlledVehicle))
print(g_currentMission.controlledVehicle.getFullName(g_currentMission.controlledVehicle))
```

or in fact also like this:

```lua
print(Vehicle.getName(g_currentMission.controlledVehicle))
print(Vehicle.getFullName(g_currentMission.controlledVehicle))
```

so in general, the `:` just means that whatever object you are calling a method on, will receive that very object as its first parameter. This fact will be repeated a couple of times in the remaining chapters in order to avoid confusion.

# Actually writing some code

## Preparing a new source code file

Using the debugger is nice for when you know the exact conditions of when you want to debug some variables. You don't always have the luxury of knowing that, though. Also, using the debugger has significantly larger cycle times.

This is when writing some code for debugging is necessary. Press the "stop" icon in the debugger in order to stop debugging and close the game at the same time. You can close GIANTS Studio for now since VS Code is much more convenient for some of the things we'll do.

Lets jump back to VS Code and create a new "FS22_Tutorial_C2.lua" file in the `scripts` folder. 

![Second lua file created](c2_res/SecondLuaFile.png)
(Don't worry about the debug_local.bat in my screenshot yet)

In order for the game to execute this lua file later, we also need to extend the `extraSourceFiles` section in the `modDesc.xml` like so:

```xml
    <extraSourceFiles>
        <sourceFile filename="scripts/FS22_Tutorial_C1.lua" />
        <sourceFile filename="scripts/FS22_Tutorial_C2.lua" />
    </extraSourceFiles>
```

Now add the following code to the new lua file:

```lua
Player.update = Utils.appendedFunction(Player.update, function(...)
    if g_currentMission ~= nil then
        local vehicle = g_currentMission.controlledVehicle
        if vehicle ~= nil then
            print(("Player is sitting in %s. This is a %s"):format(vehicle:getFullName(), vehicle.typeName))
        end
    end
end)
```

## A not about VS Code warnings

Before we analyze the code, you might notice that VS Code (or probably rather the lua language server plugin) underlines things like `Player` and `g_currentMission`. This is because VS Code does not know about globals and classes defined in GIANTS Source Code. You might consider jumping into GIANTS Studio instead, but at the time of writing this tutorial, it won't have that, either.
What you can do in VS Code is navigate to the unknown symbols of which you are sure they exist, press [Ctrl]+[.] and select "Mark '...' as defined global". This will add them to your .vscode/settings.json file. If you keep doing this, you'll more likely find typos and the like before launching FS, *unless* you added a symbol with a typo, of course.

## Our sample code explained

Back to the code, let's analyze it step by step:

The main construct here is the following:

```lua
Player.update = Utils.appendedFunction(Player.update, function(...)
end)
```

This basically tells the GIANTS Script Engine to define a function which first calls the original `Player.update` function and then calls another function we define here. That new function will replace the original `Player.update` function. At this point it's probably worth mentioning that lua doesn't care about methods vs functions, it's all a function in lua, and you not only prepend or append, you can in fact even replace the whole function. This gives script modders a lot of power, but since half of the script modders overwrite functions without calling the original function somewhere in there, this is also the major reason for mod conflicts: Any mod which gets loaded after our mod could just completely replace our function by something else and thus prevent our function from ever getting executed.

There will be tips on how to decrease the likelihood of that happening in future chapters.

We will explore how often and when that method is called later on.

The `function(...)` part basically means that at this point we don't care what kind of parameters the function has. Note that it must be `Player.update` rather than `Player:update` as otherwise appending to the function would not work. Remember `Player:update` is short for `Player.update(Player)`, which doesn't make sense here.

Next are a couple of `nil` checks. If you're coming from a different programming language, in lua, `nil` is basically `null`.

The output is then generated using 

```lua
print(("Player is sitting in %s. This is a %s"):format(vehicle:getFullName(), vehicle.typeName))
```

The `format` function is executed on a string with two string placeholders (`%s`), and the result of `getFullName()` as well as the `typeName` will be filled into these placeholders.

You could have also written it like that:

```lua
print("Player is sitting in " .. vehicle:getFullName() .. ". This is a " .. vehicle.typeName))
```

The first form is usually easier to read and maintain, though, and it allows you to define placeholders like `%.3f` which would round a floating point number to three decimal digits for you.

## Trying out the code

You have two options from here:

1. Run `copytofs.bat` in the terminal again, start FS22 and select the save game manually.
2. Find out the path to your game installation and create a debug_local.bat like this, **using your own path**:

```bat
call copytofs.bat
start "" "<your steam path>\Steam\steamapps\common\Farming Simulator 22\x64\FarmingSimulator2022Game.exe" -skipStartVideos -autoStartSavegameId 20
```

If you just tried this out and it didn't work, you probably did not fill in the path placeholder...

If you went for option 2, you can from this point on simply execute .\debug_local.bat in VS Code's terminal and it will very quickly launch you into your prepared save game.

Once ingame, open the console using the key above your tab key (usually `~` or `^`), then jump into various vehicles. You'll notice you get two calls of the function when entering a vehicle, but you won't get any when tabbing through them, so `Player.update` is maybe not the best function to use for productive code. It does its job for debugging this, though.

You might also realize there's not just `tractor` and `car`, and trucks are considered `tractor`s sometimes:
![Console output listing various print statements](c2_res/ConsoleOutput.png)