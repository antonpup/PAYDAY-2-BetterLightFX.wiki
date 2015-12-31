BetterLightFX is designed to be as mobile as possible. Here's a quick guide on how to implement BetterLightFX support into your mod.

## Registering events
First, you must register events with `BetterLightFX:RegisterEvent(name_id, {priority, enabled, blend, loop, ..., options, function}, override)`. While registering events, you need to specify an id for your event, specify its parameters such as: priority, whether or not it is supposed to loop, options, an event function, and finally if you wish to override an existing event, then you need to pass override as true as well.

### Example code:
```lua
if BetterLightFX then
    BetterLightFX:RegisterEvent("Bleedout", {priority = 60, enabled = true, loop = true, _color = Color(1, 1, 1, 1),  _progress = 0, 
        options = {
            {parameter = "enabled", typ = "bool", localization = "Enabled"},
            {parameter = "_color", typ = "color", localization = "Color"},
        },
        run = function(self, ...)
            BetterLightFX:SetColor(self._color.red, self._color.green, self._color.blue, self._progress, self.name)
            
            if self._progress >= 1 then
                BetterLightFX:EndEvent(self.name)
            end
            
            coroutine.yield()
            self._ran_once = true
        end})
    LocalizationManager:add_localized_strings( {
        ["BLFXevent_Bleedout"] = "Bleedout",
    } )
end
```

### Breakdown of example code:
First thing you must do is check whether or not BetterLightFX exists as a global variable. If not, then user doesn't have the mod or mod errored. This needs to be performed every time your code accesses BetterLightFX. Next, we register an event  with id "Bleedout", this id will be used with `BetterLightFX:StartEvent(name)`, `BetterLightFX:UpdateEvent(name, parameters)`, and `BetterLightFX:EndEvent(name)`.

The first parameter is `priority = 60`, this specifies that the event is of priority 60, and will be played over by an event of higher priority. (For example, if an event with `priority = 10` is started, then all events below priority 10 will yeild to that event).

The second parameter is `enabled = true`, this specifies that an event is enabled. This is more oriented towards options for user to enable/disable events.

Another parameter that is not mentioned in the example is `blend = true`, this allows for an event to be blended with another running event automatically. This is useful for things like damage, flashbangs, and other quick events.

The third parameter is `loop = true`, this specifies that a specific event must be ran until `BetterLightFX:EndEvent(name)` is called. If EndEvent is not called, then any event of lower priority will not be played.

The next two parameters are custom variables that can be used in the event function. `_color = Color(1, 1, 1, 1)` and `_progress = 0` These variables can be changed by user in option (if an option is defined), updated programatically with 
`BetterLightFX:UpdateEvent(name, parameters)`, and referenced in the event function.

The following parameter is for options that a user can change.
```lua
options = {
    {parameter = "enabled", typ = "bool", localization = "Enabled"},
    {parameter = "_color", typ = "color", localization = "Color"},
},
```
For this example, `enabled` and `_color` options are included. A quick rundown of an option `{parameter = "_color", typ = "color", localization = "Color"}`.
* `parameter` specifies a variable that is affected by the option. In this case `_color = Color(1, 1, 1, 1)` will be changed.
* `typ` defines the type of variable. There are 3 types: `bool` for boolean values, `color` for Color values, and `number` for numerical values.
* `localization` is the localization for the option.
* (For options of type "number") `minVal` is the minimum value an option slider is allowed to move to. (Default 0)
* (For options of type "number") `maxVal` is the maximum value an option slider is allowed to move to. (Default 0)

And finally, the event function. An event function must always be present when registering an event.
```lua
run = function(self, ...)
    BetterLightFX:SetColor(self._color.red, self._color.green, self._color.blue, self._progress, self.name)
    
    if self._progress >= 1 then
        BetterLightFX:EndEvent(self.name)
    end
    
    coroutine.yield()
    self._ran_once = true
end
```
The `run` function is used with coroutines to update events. The smallest run function is `run = function(self, ...) self._ran_once = true end`. You must always include the `self._ran_once = true` at the end of the run function, this defines when an event has ran at least once. If an event has `loop = false` then it will not run again after `self._ran_once = true` was executed.

Please note that inside the function, we are setting a color while using our previously defined variable. `BetterLightFX:SetColor(self._color.red, self._color.green, self._color.blue, self._progress, self.name)` self.name is the event name_id, as defined before. It is automatically defined during event registration.

This function has can end its own event. Variable `_progress` is updated elsewhere.
```lua
if self._progress >= 1 then
    BetterLightFX:EndEvent(self.name)
end
```

Since you can define your own event function, you can create practically any light effects. Here are a few functions that you can use.
* Since run function is used with coroutines, you can use `coroutine.yield()` to wait a small amount of time. It will also return a number of seconds yeilded.
* You can also use `BetterLightFX:wait(time)` to wait a specific amount of time (in seconds).
* Please note, if you are going to use `while true do ... end` loop inside the event function, please be sure to include either a `coroutine.yield()` or a `BetterLightFX:wait(time)` to allow for other game code to run.

And finally, you have to add localization for your event. This is done through BLT's standard localization manager.
```lua
LocalizationManager:add_localized_strings( {
    ["BLFXevent_Bleedout"] = "Bleedout",
} )
```
For your event, ensure that localization key is of format `BLFXevent_{event name}` so it can be recognized in the BetterLightFX Event Settings.

For additional event samples, please take a look at [BetterLightFX.lua](https://github.com/antonpup/PAYDAY-2-BetterLightFX/blob/master/mods/BetterLightFX/BetterLightFX.lua) function "BetterLightFX:InitEvents()"

## Starting events
After you have registered your event, you can start it by calling `BetterLightFX:StartEvent(name)`. Your event will then be started and will at least run once, (if loop is set to true, the it will run until `BetterLightFX:EndEvent(name)` is called. If your event is of lower priority than a currently active event, then it will be put on hold, until the end of all higher priority events.

### Example code:
```lua
Hooks:PostHook( PlayerDamage, "on_downed", "PlayerDamage:on_downed_BetterLightFX", function()
    if BetterLightFX then
        BetterLightFX:StartEvent("Bleedout")
    end
end )
```
### Breakdown of example code:
You don't need to use hooks to start events. As long as you call `BetterLightFX:StartEvent(name)`, your event will be started.

## Ending events
After you have started your event, you need to end it. Calling `BetterLightFX:EndEvent(name)` will end the event passed. If an event is not running, then it will not be ended. This will not end events other than `name`.

### Example code:
```lua
Hooks:PostHook( PlayerDamage, "revive", "PlayerDamage:revive_BetterLightFX", function()
    if BetterLightFX then
        BetterLightFX:EndEvent("Bleedout")
    end
end )
```

## Updating events
Parameters of any registered event can be updated, regardless of their state. `BetterLightFX:UpdateEvent(name, parameters)` will update `name` with passed `parameters`.

### Example code:
```lua
function PlayerDamage:update_downed(t, dt)
	if self._downed_timer and self._downed_paused_counter == 0 then
		self._downed_timer = self._downed_timer - dt
		if self._downed_start_time == 0 then
			self._downed_progression = 100
		else
			self._downed_progression = math.clamp(1 - self._downed_timer / self._downed_start_time, 0, 1) * 100
		end
        
        if BetterLightFX then
            BetterLightFX:UpdateEvent("Bleedout", {["_progress"] = (self._downed_progression / 100) * 1})
        end
        
		managers.environment_controller:set_downed_value(self._downed_progression)
		SoundDevice:set_rtpc("downed_state_progression", self._downed_progression)
        
        if self._downed_timer <= 0 then
            if BetterLightFX then
                BetterLightFX:EndEvent("Bleedout")
            end
        end
        
		return self._downed_timer <= 0
	end
	return false
end
```
### Breakdown of example code:
In this example UpdateEvent and EndEvent are called. The breakdown of `BetterLightFX:UpdateEvent("Bleedout", {["_progress"] = (self._downed_progression / 100) * 1})` is
* An event "Bleedout" is to be updated
* `{["_progress"] = (self._downed_progression / 100) * 1}` is an array of parameters that need to be updated.

## Setting Color of LEDs
This function, `BetterLightFX:SetColor(red, green, blue, alpha, event)` will set new colors for LightFX LEDs. The 3 colors (`red`, `green`, `blue`) and `alpha` are of [0.0 - 1.0] range. `event` is the name_id of an event trying to update the color. If the currently running event is not the passed event, then color will not be updated.

### Example code:
```lua
if BetterLightFX then
    BetterLightFX:SetColor(1, 0, 0, 1, "Bleedout")
end
```
### Breakdown of example code:
In the example, the lights are being set to completely red color, in the name of "Bleedout" event.