PTSR Hooks function just like SRB2's Hooks, interacting directly with the mod.

A function is bound to a hook by calling the `PTSR_AddHook` function:

    --A local function hooked
    local function my_onlap_hook_handler()
      
    end
    PTSR_AddHook("onlap", my_onlap_hook_handler)
    
    --An inline function hooked
    PTSR_AddHook("pfthink", function()
        --do things
    end)

This function takes two arguments: a string denoting the hook to add this function to, the function being hooked, and sometimes a third argument whose type and purpose varies depending on the hook (and which is omitted for some hooks, like this one). Some hooks use the return value of the hooked function to determine what should be done next, while other hooks do not use it. As seen in the above example, the hooked function can either be defined as a local function and then passed to `PTSR_AddHook`, or it can be defined inline during the call to `PTSR_AddHook`. The latter is useful for short functions that are only used once in the context of this particular `PTSR_AddHook` call, but if the function is long or needs to be used again elsewhere in the Lua script, the former method is preferred.

### List of hooks
***

# Player
## onparry
_Hook format:_ `PTSR_AddHook("onparry", functionname)`

_Function format:_ `function(mobj_t parrier, mobj_t foundmobj)`

_Function return value:_ Boolean (override default behavior?)

Executes when player mobj `parrier` attempts to parry `foundmobj`. If the function returns `true`, the default parrying behavior is overridden; otherwise, it will be performed after executing the function.

## onlap
_Hook format:_ `PTSR_AddHook("onlap", functionname)`

_Function format:_ `function(mobj_t lapper)`

_Function return value:_ Boolean (override default behavior?)

Executes when player mobj `lapper` attempts to start a new lap with `ptsr_forcelap` on. If the function returns `true`, the default lapping behavior is overridden; otherwise, it will be performed after executing the function.

## onbonus
_Hook format:_ `PTSR_AddHook("onbonus", functionname)`

_Function format:_ `function(player_t player)`

_Function return value:_ Boolean (override default behavior?)

Executes when PTSR gives `player` bonuses when lapping. If the function returns `true`, ring and lap bonuses will not be granted; otherwise, it will be performed after executing the function.

## onlapbonus
_Hook format:_ `PTSR_AddHook("onlapbonus", functionname)`

_Function format:_ `function(player_t player)`

_Function return value:_ Boolean (override default behavior?)

Executes when PTSR gives `player` the lap bonus when lapping. If the function returns `true`, no lap bonus will not be granted; otherwise, it will be performed after executing the function.

## onringbonus
_Hook format:_ `PTSR_AddHook("onringbonus", functionname)`

_Function format:_ `function(player_t player)`

_Function return value:_ Boolean (override default behavior?)

Executes when PTSR gives `player` the ring bonus when lapping. If the function returns `true`, no ring bonus will not be granted; otherwise, it will be performed after executing the function.

## ondamage
_Hook format:_ `PTSR_AddHook("ondamage", functionname)`

_Function format:_ `function(mobj_t target, mobj_t inflictor, mobj_t source, int damage, int damagetype)`

_Function return value:_ Boolean (override default behavior?)

Executes when player mobj `target` is damaged in PTSR. If the function returns `true`, the `target` will not take damage, lose score, and lose rings; otherwise, it will be performed after executing the function.

# Pizza Time
## onpizzatime
_Hook format:_ `PTSR_AddHook("onpizzatime", functionname)`

_Function format:_ `function()`

Executes when Pizza Time starts.

## ongameend
_Hook format:_ `PTSR_AddHook("ongameend", functionname)`

_Function format:_ `function()`

Executes when Pizza Time ends, either by everyone finishing or everyone dying.

# Pizzaface
## pfthink
_Hook format:_ `PTSR_AddHook("pfthink", functionname)`

_Function format:_ `function(mobj_t pizza)`

Executes every tic for every Pizzaface on the field. Does not run if Pizza Time has not started.

## pfdamage
_Hook format:_ `PTSR_AddHook("pfdamage", functionname)`

_Function format:_ `function(mobj_t toucher, mobj_t pizza)`

_Function return value:_ Boolean (override default behavior?)

Executes when player mobj `toucher` touches `pizza`.  If the function returns `true`, `pizza` will not tag/kill `toucher`; otherwise, it will be performed after executing the function.

## pfteleport
_Hook format:_ `PTSR_AddHook("pfteleport", functionname)`

_Function format:_ `function(mobj_t pizza)`

Executes when Pizzaface `pizza` teleports to a player. Only executes when AI Pizzafaces teleport.