## Inspiration


[luakit](https://github.com/luakit/luakit)

    - `settings` supports `settings.register()` 
    - built custom test runner, which actually seems kinda simple? Interesting that they maintain it in the same repo rather than a git submodule: [link](https://github.com/luakit/luakit/tree/develop/tests)


[luarocks](https://github.com/luarocks/luarocks)

    - [rockspec.lua](https://github.com/luarocks/luarocks/blob/master/src/luarocks/type/rockspec.lua) does schema validation.
    - somewhat unique module metatable pattern: [results.lua](https://github.com/luarocks/luarocks/blob/master/src/luarocks/results.lua)


[z.lua](https://github.com/skywind3000/z.lua/blob/master/z.lua)

All one-file approach (2700 loc).

[luacheck](https://github.com/mpeterv/luacheck)

Especially the tests & [spec/helper.lua](https://github.com/mpeterv/luacheck/blob/master/spec/helper.lua)

[lor](https://github.com/sumory/lor/tree/master/lib/lor/lib)

a fast, minimalist web framework.
Notable for design pattern used for `middleware` module.


[lain](https://github.com/lcpz/lain)

awesomewm component library.
Notable for using `gears` (dependency injection) see [separators.lua](https://github.com/lcpz/lain/blob/master/util/separators.lua)

[Jumper](https://github.com/Yonaba/Jumper)

Notable for module design pattern. See [path.lua](https://github.com/Yonaba/Jumper/blob/master/jumper/core/path.lua)



[rxi/lite](https://github.com/rxi/lite)

Fantastically modular design. Lots to learn from this:

    - https://github.com/rxi/lite/blob/master/data/core/init.lua
    - https://github.com/rxi/lite/blob/master/data/core/object.lua
    - https://github.com/rxi/lite/blob/master/data/core/common.lua
    - https://github.com/rxi/lite/blob/master/data/core/view.lua
    - https://github.com/rxi/lite/blob/master/data/core/config.lua

[hhtwm/init.lua](https://github.com/szymonkaliski/hhtwm/blob/master/hhtwm/init.lua)

Probably the best source of inspo, esp. the module.cache = {…} implementation. Note that it uses `hs._asm.undocumented.spaces`, though, and we'd like to avoid adding another dependency.

[megalithic/window.lua](https://github.com/megalithic/dotfiles/blob/master/hammerspoon/hammerspoon.symlink/ext/window.lua)

 - [/utils/wm/window-handlers.lua](https://github.com/megalithic/dotfiles/blob/master/hammerspoon/hammerspoon.symlink/utils/wm/window-handlers.lua)
 - [/utils/wm/init.lua](https://github.com/megalithic/dotfiles/blob/master/hammerspoon/hammerspoon.symlink/utils/wm/init.lua)

[window_set.lua](https://github.com/macrael/panes/blob/master/Panes.spoon/window_set.lua)

Seems similar to what stackline is doing, but it didn't run w/ SpoonInstall so I haven't used it yet

See how they manage window indicators:

- single (full-frame) canvas
- window methods set indicator = nil to kill
- [window.lua#L249](https://github.com/xcv58/Hammerspoon-xcv58/blob/master/hammerspoon/window.lua#L249)

**Others**

- [draw_border.lua](https://github.com/lanlan47879/dotfiles/blob/master/hammerspoon/config/draw_border.lua): Simple script to draw border on active window
- [status-display.lua](https://github.com/andweeb/ki/blob/master/src/status-display.lua): Ki status-display. He clears canvas elements *in the draw method*! This might work well, esp.  for updating.
- [Indicator_KE.lua](https://github.com/spring-haru/.hammerspoon/blob/master/Indicator_KE.lua): Another project, Indicator_KE.lua, does the same thing.
- [msteams.lua](https://github.com/thenoseman/zsh_config/blob/master/home/.hammerspoon/msteams.lua)
- [window.lua](https://github.com/NTT123/hswm/blob/master/window.lua): See how they manage tracking borders on windows as they're moved / resized
- [preocas.lua](https://github.com/asmagill/hammerspoon-config-take2/blob/master/preocas.lua): Complicated canvas stuff (asmagill)
- [quickPreview.lua](https://github.com/asmagill/hammerspoon-config-take2/blob/master/utils/_actions/_off/quickPreview.lua): Uses metatables to do canvas stuff. I don't really get it.
- [.hammerspoon/bar](https://github.com/goweiwen/dotfiles/tree/master/hammerspoon/.hammerspoon/bar):Status bar. Not *that* useful, for my purposes.
- [dashboard.lua](https://github.com/hollandan/hammerspoon/blob/master/dashboard.lua): This looks a little too simple, which might mean it's worth a second look later
- [colorboard.lua](https://github.com/CommandPost/CommandPost/blob/develop/src/plugins/finalcutpro/touchbar/widgets/colorboard.lua): CommandPost Colorboard The opposite of above, this is *complicated*!  Lots of state management, but not sure how applicable it is for stackline.
- [statuslets.lua](https://github.com/cmsj/hammerspoon-config/blob/master/statuslets.lua): statuslets
