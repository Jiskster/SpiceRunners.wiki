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