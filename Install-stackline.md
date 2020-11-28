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

1. Open the hammerspoon console via the menu bar
2. Type `hs.ipc.cliInstall()` and hit return


<table>
<tbody>
<thead>
 <th>First, open the hammerspoon console via the menu bar</th>
 <th>Next, type `hs.ipc.cliInstall()` and hit return</th>
</thead>
  <tr>
    <td>
       <img src="https://user-images.githubusercontent.com/1683979/90970190-66513400-e4b6-11ea-9385-6e31571fd013.png"/>
    </td>
    <td>
       <img src="https://user-images.githubusercontent.com/1683979/100527995-a3e7ec00-318c-11eb-8e4c-7451848aae31.png"/>
    </td>
  </tr>
</tbody>
</table>


Finally confirm that `hs` is now available by entering the following in your terminal (shell):

```sh
❯ which hs
/usr/local/bin/hs
```

If the of `which hs` is `/usr/local/bin/hs`, then the Hammerspoon cli is correctly instealled!

---

**[Next: Updating stackline →](https://github.com/AdamWagner/stackline/wiki/Updating-stackline)**
