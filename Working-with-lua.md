- [lua package manager](#install-`luarocks`)

---

## install `luarocks`


`luarocks` is the package manager for the Lua programming language. It is the easiest way to install each of the lua development tools described below.

```sh
brew install luarocks
```

---

## setup lua language-server-protocol in neovim

```sh 
luarocks install lua-lsp
```

Add this section to your `coc-settings.json`:

```json
"languageserver": {
 "lua": { 
    "command": "lua-lsp" , 
    "filetypes": [ "lua" ],
    "rootPatterns": [".git/", "init.lua"],
 },
},
"diagnostic-languageserver.formatters": {
    "lua-format": {
        "command": "lua-format",
        "args": ["-c", "~/.config/luaformatter/config.yaml"]

    }
},
```

---

## Linting with luacheck

If you're not using VS Code, there is still hope. Here's my setup with `neovim`:


```sh 
luarocks install luacheck
```

`~/.luacheckrc` config file:

```lua
-- vim:set ft=lua:
stds.hs = {
    globals = {
        hs = {other_fields = true},
        spoon = {other_fields = true},
        vim = {other_fields = true},
    },
}

exclude_files = {"/Users/adamwagner/.luacheckrc"}

std = 'max+hs'
allow_defined = true

globals = {"hs", "rawrequire"}

ignore = {
    "113",
    "211/_.*", -- unused local var, except when prefixed with  "_"
    "212/_.*", -- unused argument, except when prefixed with  "_"
    "213/_.*", -- unused var in loop, except when prefixed with "_"
    "212/self", -- ignore self
    "631",
    "614",
}

-- "423", -- Shadowing a loop variable
-- "211", -- Unused local variable
-- "212", -- Unused argument
-- "213", -- Unused loop variable

```

**`.luacheckrc` inspiration**:

- https://github.com/jaythomas/love-experiment/blob/1aa201e0e6b78639ba778f3e6a78c337f051fea6/.luacheckrc                                                           
- https://github.com/d954mas/indicator-2019/blob/fef7bb8a01fbb7addb6dafa7b29b18cd05a246dc/.luacheckrc                                                              
- https://github.com/Hugheth/shed-wars/blob/2eeff7353806226b48fed7eef11e3d3ea466417c/.luacheckrc                                                                   


### Config `lua-lsp` and `luacheck` for `coc.nvim`:

Add this section to your `coc-settings.json`:

```json
"diagnostic-languageserver.filetypes": {
    "lua": "luacheck"
},
```

---

## Lua formatter

```sh
luarocks install luaformatter
```

Add this section to your `coc-settings.json`:

```json
"diagnostic-languageserver.formatFiletypes": {
    "lua": "lua-format"
},
```

---

## Debugging lua

_note_: I haven't set this up yet, so can't vouch for it.

[renatomaia/loop-debugging](https://github.com/renatomaia/loop-debugging)

>LOOP classes of debugging utilities for Lua.


[debugger.lua](https://github.com/slembcke/debugger.lua)

>A simple, embedabble CLI debugger for Lua.

---

## Lua libraries & utilities

Lua's stdlib is very thin, to say the least. Many common operations and patterns will require you to either find a library or write your own. The upside is a sort of _charm_ that is earned by rolling your own low-level utils. Or, at minimum, researching available libraries and deciding which is best.

---

### Caching & queing in lua

[pyericz/LuaWorkQueue](https://github.com/pyericz/LuaWorkQueue/tree/master/src)

>A work queue implementation written in Lua.

[darkwark/queue-lua](https://github.com/darkwark/queue-lua)

>Queue implementation for Lua and PICO-8 Newer (2020)

[hewenning/Lua-Container](https://github.com/hewenning/Lua-Container/blob/master/Container.lua)

>🌏 Implement various containers, stack, queue, priority queue, heap, A\* algorithms, etc. through Lua.

[KurtLoeffler/Lua_CachePool](https://github.com/KurtLoeffler/Lua_CachePool)

>A lua library for creating pools of cached objects.

---

### Functional utility belt

[Yonaba/Moses](https://github.com/Yonaba/Moses) is clearly the leading functional utility library for lua. I chose _not_ to use `Moses` in stackline due to it's multi-file architecture. It's meant to be installed with `luarocks`, which increases installation complexity. Setting that aside, browsing the `Moses` sourcecode is generally instructive.

---

**[Next: Working with Hammerspoon →](https://github.com/AdamWagner/stackline/wiki/Working-with-Hammerspoon)**


