Any `stackline` method may be called from the Hammerspoon console (or on your terminal via the `hs` cli or ipc port).

Likewise, any `stackline` method can be bound to a key combo in your Hammerspoon config. Toggling of configuration options such as `appearance.showIcons` is an obvious use-case, but _any_ Stackline method may be bound to any key combo you wish.


Let's take a closer look at the typical scenario: toggling between indicator _icons_ and indicator _pills/blobs_ with `cmd + alt + t`.

### Toggle indicator icons

If you use `shkd`, you can bind a key combo to toggle icons `~/.skhdrc` file using the hammerspoon cli we installed earlier.

```sh
# if this doesn't work, try using the absolute path to the hammerspoon cli: /usr/local/bin/hs
shift + alt - b :  echo ":toggle_icons:1" | hs -m stackline-config
```

Alternatively, you can control stackline by accessing the instance directly via Hammerspoon.

For example, to bind a key combo to toggle icons, you could add the following to your `~/.hammerspoon/init.lua` file, _after_ requiring the stackline module & assigning a local variable `stackline`:

```lua
stackline = require "stackline.stackline.stackline" -- you should already have this line ;-)

-- bind alt+ctrl+t to toggle stackline icons
hs.hotkey.bind({'alt', 'ctrl'}, 't', function()
    stackline.manager:toggleIcons()
end)
```

---

**[Next: Working with lua →](https://github.com/AdamWagner/stackline/wiki/Workign-with-lua)**

