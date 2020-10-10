## Tired of wrapping test commands in `hs.inspect(…)`?

There's an undocumented function to preproccess console input: `hs._consoleInputPreparser`

You can set this to always wrap your input in `hs.inspect` with a custom depth:

```lua
hs._consoleInputPreparser = function(s) return 'hs.inspect('..s..', { depth = 2 } )' end
hs._consoleInputPreparser = function(s) return 'u.toJson('..s..')' end
```


## Working with async in Hammerspoon

`hs.task` is async. There are 2 ways to deal with this:

1. `hs.timer.waitUntil(pollingCallback, func)`
2. `hs.task.new(…):start():waitUntilUNex()`

The 1st polls a callback to check if the expected result of the async task has
materialized.
The 2nd makes `hs.task` synchronous.

The docs strongly discourage use of the 2nd approach, but as long as there isn't
background work that could be done while waiting (there isn't in the use case
I'm thinking of), then it should be slightly _faster_ than polling since the
callback will fire immediately when the task completes. It also saves the cycles
needed to poll in the first place.

```lua
-- Wait until the win.stackIdx is set from async shell script
 hs.task.new("/usr/local/bin/dash", function(_code, stdout, stderr)
   callback(stdout)
 end, {cmd, args}):start():waitUntilExit()

 -- NOTE: timer.waitUntil is like 'await' in javascript
 hs.timer.waitUntil(winIdxIsSet, function() return data end)

-- Checker func to confirm that win.stackIdx is set 
-- For hs.timer.waitUntil
-- NOTE: Temporarily using hs.task:waitUntilExit() to accomplish the
-- same thing
function winIdxIsSet()
    if win.stackIdx ~= nil then
        return true
    end
end 
```



## Using hs.canvas

Yet another project has a similar take:

```lua
if canvas then
   canvas:delete()
end
```

Clear any pre-existing status display canvases

```lua
     for state, display in pairs(self.displays) do
        if display ~= nil then
            display:delete()
            self.displays[state] = nil
        end
     end
```

---

**[Next: Changelog →](https://github.com/AdamWagner/stackline/wiki/Changelog)**

