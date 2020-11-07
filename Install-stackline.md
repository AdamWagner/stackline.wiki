# Installing stackline

1. Clone the repo into ~/.hammerspoon/stackline
2. Install the hammerspoon cli tool

## 1. Clone the repo into ~/.hammerspoon/stackline

```sh
# Get the repo
git clone https://github.com/AdamWagner/stackline.git ~/.hammerspoon/stackline
```

Now your `~/.hammerspoon` directory should look like this:

```
❯ tree ~/.hammerspoon

├── init.lua                  ← This is your main Hammerspoon config file
└── stackline
  ├── bin
  │   └── yabai-get-stack-idx
  ├── conf.lua
  ├── stackline
  │   ├── configmanager.lua
  │   ├── query.lua
  │   ├── stack.lua
  │   ├── stackline.lua
  │   ├── stackmanager.lua
  │   └── window.lua
  └── lib
      ├── debug.lua
      ├── json.lua
      ├── utils.lua
      └── valid.lua
      └── …
```


## Initialize stackline in your hammerspoon config file

Hammerspoon's main config file lives at `~/.hammerspoon/init.lua`. This is where you'll initialize stackline.

Open `~/.hammerspoon/init.lua` in your favorite editor and enter the code below:

```lua
-- require the main stackline module and assign to global var 'stackline'
stackline = require 'stackline.stackline.stackline'

-- initialize stackline!
stackline:init()
```

That's all you should need to get a basic Stackline setup running.

You can also [pass in a configuration table](https://github.com/AdamWagner/stackline/wiki/Configuring-stackline) to customize stackline features & behavior (completely optional).

## 2. Install the hammerspoon cli tool

Open the hammerspoon console via the menu bar, type `hs.ipc.cliInstall()`, and hit return.

Confirm that `hs` is now available:

```sh
❯ which hs
/usr/local/bin/hs
```

---

**[Next: Updating stackline →](https://github.com/AdamWagner/stackline/wiki/Updating-stackline)**
